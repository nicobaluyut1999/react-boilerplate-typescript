# Architecture

How the application is put together and what happens at runtime, from the browser loading `index.html` to a saga writing API results into the store. The root README gives a [shorter overview](../README.md#architecture). This page goes into the details and points to the files involved.

- [System overview](#system-overview)
- [Application startup](#application-startup)
- [Components and containers](#components-and-containers)
- [Redux store setup](#redux-store-setup)
- [How a dispatched action is processed](#how-a-dispatched-action-is-processed)
- [Lazy-loaded pages, reducers and sagas](#lazy-loaded-pages-reducers-and-sagas)
- [Routing and navigation](#routing-and-navigation)
- [API communication and error flow](#api-communication-and-error-flow)
- [Internationalization at runtime](#internationalization-at-runtime)
- [Build time and runtime](#build-time-and-runtime)

## System overview

```mermaid
flowchart LR
  subgraph browser["Browser"]
    html["index.html<br/>#app mount node"]
    sw["Service worker<br/>(production only)"]
    subgraph spa["React application"]
      providers["Providers<br/>Redux · Intl · Router · Helmet"]
      pages["Pages<br/>(lazy chunks)"]
      store["Redux store<br/>+ saga middleware"]
    end
  end
  server["Express server<br/>dev: webpack middleware<br/>prod: static build/"]
  github["GitHub REST API<br/>api.github.com"]

  server -- "HTML, JS chunks" --> html
  html --> providers --> pages
  pages <--> store
  store -- "saga: fetch" --> github
  sw -. "caches assets" .-> html
```

The browser receives a single-page application: one HTML shell plus JavaScript chunks, from Express in development and from Express or any static web server in production. There is no backend API in this repository. The only network call goes directly from the browser to `api.github.com`.

## Application startup

[`app/app.tsx`](../app/app.tsx) is the webpack entry point. In order, it:

1. **Loads polyfills.** `react-app-polyfill/ie11` (`Promise`, `fetch`, `Object.assign`, `Symbol`, `Array.from`) and `react-app-polyfill/stable` (core-js stable features) come first.
2. **Imports global CSS and assets.** `sanitize.css`, plus `favicon.ico` and `.htaccess` through inline `file-loader` imports, which copy them into `build/`.
3. **Watches for the web font.** `FontFaceObserver` waits for Open Sans (linked in [`app/index.html`](../app/index.html)) and then adds `fontLoaded` to `<body>`. [`app/global-styles.ts`](../app/global-styles.ts) switches the font family on that class.
4. **Creates the store.** `configureStore({}, history)` uses the browser history singleton from [`app/utils/history.ts`](../app/utils/history.ts).
5. **Defines the provider tree:**

   ```text
   Provider (react-redux)
   └── LanguageProvider        – IntlProvider fed by state.language.locale
       └── ConnectedRouter      – syncs history into state.router
           └── HelmetProvider   – per-page <head> management
               └── App          – Header, route Switch, Footer, GlobalStyle
   ```

6. **Renders, polyfilling `Intl` only if needed.** If `window.Intl` is missing, it first imports the `intl` polyfill and the `en` and `de` locale data as separate chunks, then renders. Otherwise it renders straight away with `ReactDOM.render` (the React 16 API).
7. **Sets up hot reloading of translations in development:** `module.hot.accept(['./i18n'], …)` re-renders with the new messages.
8. **Installs the service worker in production:** `OfflinePluginRuntime.install()`, last of all, so that a failure earlier on prevents it from installing.

```mermaid
sequenceDiagram
  participant B as Browser
  participant E as app.tsx
  participant S as configureStore
  participant R as ReactDOM

  B->>E: load runtime, vendor and main chunks
  E->>E: polyfills, sanitize.css, FontFaceObserver
  E->>S: configureStore({}, history)
  S-->>E: store (global, language, router reducers)
  alt window.Intl missing
    E->>B: import intl and locale data chunks
  end
  E->>R: render providers and App into #app
  opt NODE_ENV is production
    E->>B: OfflinePluginRuntime.install()
  end
```

## Components and containers

| Folder | What belongs there | Examples |
| --- | --- | --- |
| [`app/components/`](../app/components) | Presentation only: everything comes in through props, with no store access and no route of its own | `Button`, `List`, `ListItem`, `LoadingIndicator`, `Header`, `Footer`, `ReposList`, `Toggle` |
| [`app/containers/`](../app/containers) | Pages (route targets), modules that read or write the store, and modules that own a state slice | `App` (layout and routes), `HomePage`, `FeaturePage`, `NotFoundPage`, `LanguageProvider`, `LocaleToggle`, `RepoListItem` |

The rule is about *store access*, not size. `RepoListItem` is a container only because it reads `currentUser` with `useSelector`. `Footer` is a component even though it renders the `LocaleToggle` container. `FeaturePage` and `NotFoundPage` are static pages, but they live in `containers/` because they are route targets.

Containers use the React-Redux hooks API (`useSelector`, `useDispatch`) rather than `connect`. Small styled-components that belong to one module live in the same folder (`HomePage/Form.ts`, `HomePage/Input.ts`).

## Redux store setup

[`app/configureStore.ts`](../app/configureStore.ts) sets up the store:

```mermaid
flowchart TB
  subgraph enhancer["enhancer (composeWithDevTools outside production)"]
    am["applyMiddleware(sagaMiddleware, routerMiddleware(history))"]
    inj["createInjectorsEnhancer({ createReducer, runSaga })"]
  end
  cr["createReducer()<br/>app/reducers.ts"] --> store["createStore(rootReducer, initialState, enhancer)"]
  enhancer --> store
  store --> ext["store.runSaga · store.injectedReducers · store.injectedSagas"]
```

**State shape:**

| Key | Reducer | Present | Type |
| --- | --- | --- | --- |
| `global` | [`containers/App/reducer.ts`](../app/containers/App/reducer.ts) | Always | `{ loading, error, currentUser, userData: { repos } }` |
| `language` | [`containers/LanguageProvider/reducer.ts`](../app/containers/LanguageProvider/reducer.ts) | Always | `{ locale }` |
| `router` | `connectRouter(history)` | Always | connected-react-router `RouterState` (`location`, `action`) |
| `home` | [`containers/HomePage/reducer.ts`](../app/containers/HomePage/reducer.ts) | After `HomePage` first renders | `{ username }` |

All of these are declared in `ApplicationRootState` ([`app/types/index.ts`](../app/types/index.ts)), which also has a `test: any` key used only in tests.

**Development tools.** Outside production, the enhancers are wrapped with `composeWithDevTools`, which connects to the Redux DevTools browser extension. Redux-Saga's monitor is left commented out in the code because it didn't support redux-saga 1.x at the time.

**Hot reloading.** When `reducers.ts` changes, `forceReducerReload(store)` rebuilds the root reducer while keeping every injected reducer.

## How a dispatched action is processed

Middleware runs in the order given to `applyMiddleware`: saga middleware first, then the router middleware.

```mermaid
sequenceDiagram
  participant C as Component
  participant SM as sagaMiddleware
  participant RM as routerMiddleware
  participant Red as Root reducer
  participant Sg as Running sagas
  participant UI as useSelector subscribers

  C->>SM: dispatch(action)
  SM->>RM: next(action)
  Note over RM: handles history actions (push, replace)<br/>passes everything else on
  RM->>Red: next(action)
  Red-->>UI: new state, components re-render
  SM->>Sg: then emits action to take / takeLatest
  Sg->>SM: put(effect) dispatches follow-up actions
```

In redux-saga 1.x, the saga middleware passes an action to the reducers **before** sagas see it. So when `getRepos` starts, the reducer has already handled `LOAD_REPOS` and the state shows `loading: true`.

## Lazy-loaded pages, reducers and sagas

Code is split at two levels.

1. **Route chunks.** Each page's `Loadable.tsx` calls [`utils/loadable`](../app/utils/loadable.tsx), which wraps `React.lazy(() => import('./index'))` in `<Suspense>`. webpack puts each `import()` into its own chunk. All three pages show `LoadingIndicator` while their chunk loads. Without a `fallback` option, `loadable` would render nothing.
2. **State modules.** A page's reducer and saga are part of the page's chunk, and are added to the store when the page first renders:

```mermaid
sequenceDiagram
  participant R as Router
  participant L as Loadable (Suspense)
  participant W as webpack runtime
  participant H as HomePage
  participant I as redux-injectors
  participant St as Store

  R->>L: match "/"
  L->>W: import('./index')
  W-->>L: HomePage chunk (component, reducer, saga)
  L->>H: first render
  H->>St: useSelector, falls back to initialState until injected
  H->>I: useInjectReducer({ key: 'home' })
  I->>St: replaceReducer(createReducer({ home }))
  H->>I: useInjectSaga({ key: 'home' })
  I->>St: runSaga(githubData), watcher starts (mode DAEMON)
```

Details from redux-injectors 1.3:

- **Injection runs during render, synchronously,** guarded by a `useRef`, not in an effect. `HomePage` calls `useSelector` before its injection hooks, so its selectors fall back to `initialState` on the first render.
- **Reducers are never removed.** Injecting the same key again does nothing unless the reducer function itself has changed, which is how hot reloading replaces it.
- **Sagas default to `DAEMON` mode:** started once and never cancelled. `HomePage` uses the default, so its `githubData` watcher keeps running after you navigate away. The comment in [`HomePage/saga.ts`](../app/containers/HomePage/saga.ts) that says it is "cancelled automatically on component unmount" is wrong for this mode. Pass `mode: SagaInjectionModes.RESTART_ON_REMOUNT` if you want sagas tied to the component's lifetime.
- **Injection keys are typed.** [`utils/redux-injectors.tsx`](../app/utils/redux-injectors.tsx) re-exports the hooks with `key: keyof ApplicationRootState`.

## Routing and navigation

- **One history object.** [`utils/history.ts`](../app/utils/history.ts) creates the browser history once. `ConnectedRouter`, `connectRouter` and `routerMiddleware` all use it.
- **Routes** are defined in [`containers/App/index.tsx`](../app/containers/App/index.tsx) with React Router 5's `<Switch>`: `/` (exact) → `HomePage`, `/features` → `FeaturePage`, everything else → `NotFoundPage`.
- **Router state is kept in Redux.** Every navigation dispatches connected-react-router's `LOCATION_CHANGE` and updates `state.router`. `makeSelectLocation()` in [`containers/App/selectors.ts`](../app/containers/App/selectors.ts) reads it. Code can also navigate by dispatching `push('/path')` from `connected-react-router`, which works from sagas too. The app itself navigates only through the header's `<Link>`s ([`components/Header/HeaderLink.ts`](../app/components/Header/HeaderLink.ts)).
- **Deep links need a server fallback.** Because routing happens in the browser, the server must return `index.html` for unknown paths. The development server, the production Express server, [`app/.htaccess`](../app/.htaccess) and [`app/.nginx.conf`](../app/.nginx.conf) all do this. See [build-and-deployment.md](build-and-deployment.md#deployment-options).
- **Page metadata.** `App` sets a title template (`%s - React.js Boilerplate`). Each page sets its own `<title>` and description with react-helmet-async's `<Helmet>`.

## API communication and error flow

[`utils/request.ts`](../app/utils/request.ts) is a thin wrapper around the global `fetch`. In older browsers, `fetch` comes from the `whatwg-fetch` polyfill included in `react-app-polyfill/ie11`, which `app.tsx` imports first. Tests import `whatwg-fetch` themselves for `Response`.

```mermaid
flowchart LR
  call["request(url, options)"] --> f["await fetch()"]
  f --> chk{"status 2xx?"}
  chk -- no --> err["throw ResponseError<br/>(.response = Response)"]
  chk -- yes --> nc{"204 or 205?"}
  nc -- yes --> nul["resolve null"]
  nc -- no --> json["resolve response.json()"]
  f -- network failure --> rej["fetch rejects (TypeError)"]
```

For the repository search:

1. `HomePage` dispatches `loadRepos()` when the form is submitted (or on mount, if a username is already in the store).
2. The `global` reducer sets `loading: true`, `error: false` and empties `repos`.
3. `getRepos` reads `username` with `select`, then calls `GET https://api.github.com/users/<username>/repos?type=all&sort=updated`.
4. Success: `reposLoaded(repos, username)` stores the repositories and `currentUser`.
5. Failure: `repoLoadingError(err)` stores the caught **error object** in `state.global.error`. [`ReposList`](../app/components/ReposList/index.tsx) only checks `error !== false` and shows a generic "Something went wrong" message.

Points to be aware of:

- **The username isn't escaped.** It is put into the URL without `encodeURIComponent` (the reducer only strips `@`).
- **Requests are unauthenticated.** GitHub's REST API allows only a small number of unauthenticated requests per hour per IP address.
- **Errors are stored as objects.** Keeping `Error`/`ResponseError` objects in state works, but they aren't serializable: they don't display well in DevTools and would be flagged by Redux Toolkit's serializability check. [code-samples.md](general/code-samples.md#8-sagas-and-api-error-handling) shows a version that stores a message instead.
- **There is no request cancellation at the `fetch` level.** `takeLatest` cancels the saga, but the HTTP request still completes.

## Internationalization at runtime

- **Locale.** `state.language.locale` starts as `DEFAULT_LOCALE` (`'en'`, from [`app/locales.ts`](../app/locales.ts)). [`LocaleToggle`](../app/containers/LocaleToggle/index.tsx) (rendered in the footer) dispatches `changeLocale`.
- **Messages.** [`app/i18n.ts`](../app/i18n.ts) loads the `en` and `de` JSON files when the app starts, registers react-intl locale data with `addLocaleData` (a react-intl 2 API), and fills any key missing from `de` with the English text. `LanguageProvider` passes `messages[locale]` to `IntlProvider`.
- **Rendering.** Components render `<FormattedMessage>` and `<FormattedNumber>` from descriptors defined with `defineMessages` in each module's `messages.ts`.
- **Build-time support.** `npm run extract-intl` gathers descriptors into the translation files, and `npm run generate language` adds a new locale to `i18n.ts`, `locales.ts`, `app.tsx` and the translations folder.
- **The `i18n.ts` file uses CommonJS-style `require`** because the extraction script loads it outside webpack.

## Build time and runtime

| Concern | Build time (webpack) | Runtime (browser) |
| --- | --- | --- |
| TypeScript | ts-loader removes types; fork-ts-checker type-checks in a separate process | No type information |
| Syntax and JSX | Babel transpiles to ES5 by default and applies the styled-components and hot-loader plugins | Polyfills from `react-app-polyfill` |
| Code splitting | Each `import()` becomes a chunk; vendor code is split into one `npm.<package>` chunk per package in production | Chunks are fetched when a route first renders |
| State modules | Bundled into each page's chunk | Added to the store on first render |
| Styles | styled-components templates stay in the JavaScript; sanitize.css goes through css-loader/style-loader | Styles injected into `<style>` tags |
| Assets | Images up to 10 KB inlined (url-loader), larger ones get hashed file names; PNGs optimized | Loaded by URL |
| Offline | offline-plugin generates `sw.js` with a list of assets to cache; webpack-pwa-manifest generates the manifest and icons | Service worker registered in production; network-first strategy |
| Environment | `process.env.NODE_ENV` replaced at build time (defaults to `development`) | Code for the other environment is removed from production bundles |

Details of each webpack configuration are in [build-and-deployment.md](build-and-deployment.md).
