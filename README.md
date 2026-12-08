# React Boilerplate TypeScript

[![Status: archived upstream](https://img.shields.io/badge/status-archived%20upstream-lightgrey)](#project-maintenance-and-attribution)
[![React 16.13](https://img.shields.io/badge/React-16.13-61DAFB?logo=react&logoColor=white)](https://legacy.reactjs.org/)
[![TypeScript 3.8](https://img.shields.io/badge/TypeScript-3.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Redux 4 + Redux-Saga 1](https://img.shields.io/badge/Redux%204-Redux--Saga%201-764ABC?logo=redux&logoColor=white)](https://redux-saga.js.org/)
[![webpack 4](https://img.shields.io/badge/webpack-4.42-8DD6F9?logo=webpack&logoColor=black)](https://v4.webpack.js.org/)
[![Jest 25](https://img.shields.io/badge/Jest-25-C21325?logo=jest&logoColor=white)](https://jestjs.io/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE.md)

The TypeScript port of [react-boilerplate](https://github.com/react-boilerplate/react-boilerplate): a starter for single-page React apps that wires up Redux, Redux-Saga, routes split into separate code bundles, translations and offline support. It includes a small demo app that lists a GitHub user's repositories.

> [!IMPORTANT]
> **The upstream project is archived, and this is a legacy codebase.** This repository, maintained by [Nico Baluyut](https://github.com/nicobaluyut1999), is a copy of the final release (v4.1.0, April 2020) of [react-boilerplate/react-boilerplate-typescript](https://github.com/react-boilerplate/react-boilerplate-typescript). That repository is archived, and its maintainers moved development to [react-boilerplate-cra-template](https://github.com/react-boilerplate/react-boilerplate-cra-template). Changes here since that release are limited to documentation and project metadata: the application code is unchanged, and its dependencies date from early 2020 (React 16.13, TypeScript 3.8, webpack 4). Read [Known Limitations](#known-limitations) before running it.

## Contents

- [Overview](#overview)
- [Technical Stack](#technical-stack)
- [Architecture](#architecture)
- [Key Features](#key-features)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Development Commands](#development-commands)
- [Testing and Code Quality](#testing-and-code-quality)
- [Engineering Decisions](#engineering-decisions)
- [Known Limitations](#known-limitations)
- [Project Maintenance and Attribution](#project-maintenance-and-attribution)
- [License](#license)

## Overview

Wiring a React app to Redux, async side effects, routing, translations, a production webpack build and a test setup takes a lot of repetitive configuration, and every team tends to do it slightly differently. react-boilerplate packaged one opinionated, fully tested version of that setup. This port rewrites it in TypeScript.

It addresses three problems:

- **Keeping the app maintainable as it grows.** Each feature lives in its own folder with its own state, side effects, messages and tests. A route's reducer and saga are added to the store only when the route loads, so the initial bundle and the root reducer don't grow with every feature.
- **Type safety across the Redux layer.** Action types are derived from the action creators, reducers receive a union of those types, and the root state type checks every selector and every reducer-injection key.
- **Consistency.** Code generators create new components, containers and languages that follow the same structure and include tests.

## Technical Stack

Versions are the exact pins in [`package.json`](package.json).

| Area | Technologies |
| --- | --- |
| Language | TypeScript 3.8.2 (`strict`, with `noImplicitAny` and `strictFunctionTypes` turned off) |
| UI | React 16.13.0, react-dom (via `@hot-loader/react-dom`), react-helmet-async 1.0.4 |
| State | Redux 4.0.5, React-Redux 7.2.0 (hooks API), Reselect 4.0.0, typesafe-actions 5.1.0 |
| Side effects | Redux-Saga 1.1.3, redux-injectors 1.3.0 |
| Routing | React Router 5.1.2, connected-react-router 6.8.0, history 4.10.1 |
| Styling | styled-components 4.3.2, sanitize.css 11 |
| Internationalization | react-intl 2.9.0, `intl` polyfill (loaded only when the browser lacks `Intl`) |
| Build | webpack 4.42.0, ts-loader 6 + Babel 7.9 (`@babel/preset-env`, `@babel/preset-react`), fork-ts-checker-webpack-plugin, Terser, compression-webpack-plugin |
| Offline / PWA | offline-plugin 5.0.7 (service worker), webpack-pwa-manifest |
| Server | Express 4.17 with webpack-dev-middleware and webpack-hot-middleware; optional ngrok tunnel |
| Testing | Jest 25 with ts-jest, React Testing Library 10, jest-dom, jest-styled-components, react-test-renderer |
| Code quality | ESLint 6 (`airbnb-typescript`, `react-hooks`, `jsx-a11y`, `redux-saga` plugins), Prettier 2.0, stylelint 13 (styled-components processor), husky + lint-staged |
| Scaffolding | Plop 2.6 |

The project contains no GraphQL or Apollo code. Its only network call goes to the GitHub REST API through a small `fetch` wrapper.

## Architecture

### Layers

- **Components** ([`app/components/`](app/components)): presentational building blocks (`Button`, `List`, `Header`, `Toggle`, and so on). They are mostly stateless, styled with styled-components, and have no knowledge of the store.
- **Containers** ([`app/containers/`](app/containers)): pages and stateful features. Each container reads from and writes to the store with `useSelector` and `useDispatch`, and keeps its Redux code beside it:

  ```text
  containers/HomePage/
  ├── index.tsx       # the page component
  ├── Loadable.tsx    # code-split entry point
  ├── actions.ts      # action creators (typesafe-actions)
  ├── constants.ts    # action type enum
  ├── reducer.ts      # state slice
  ├── saga.ts         # side effects
  ├── selectors.ts    # memoized selectors (reselect)
  ├── types.ts        # ContainerState / ContainerActions
  ├── messages.ts     # react-intl message descriptors
  └── tests/
  ```

### Application and store composition

```mermaid
flowchart TD
  entry["app/app.tsx"] --> providers["Provider → LanguageProvider → ConnectedRouter → HelmetProvider"]
  providers --> app["containers/App<br/>Header · route Switch · Footer"]
  app -->|"/"| home["HomePage (lazy chunk)"]
  app -->|"/features"| feature["FeaturePage (lazy chunk)"]
  app -->|"no match"| notfound["NotFoundPage (lazy chunk)"]

  subgraph store["Redux store — configureStore.ts"]
    mw["Middleware<br/>redux-saga · routerMiddleware"]
    staticR["Reducers present at startup<br/>global · language · router"]
    injected["Added at runtime<br/>home reducer + home saga"]
  end

  home -- "useInjectReducer / useInjectSaga" --> injected
  home -- "dispatch" --> mw
  home -- "useSelector (reselect)" --> staticR
```

- **Store setup** ([`app/configureStore.ts`](app/configureStore.ts)) applies the saga middleware and `routerMiddleware(history)`, then adds the `createInjectorsEnhancer` from redux-injectors. In development the store is wrapped with Redux DevTools.
- **Root reducer** ([`app/reducers.ts`](app/reducers.ts)) combines `global`, `language` and `router` with any reducers that have been injected. When the reducers file changes, the store reloads it without a full page refresh.
- **Runtime injection.** [`app/utils/redux-injectors.tsx`](app/utils/redux-injectors.tsx) wraps redux-injectors' hooks so that the `key` must be a key of `ApplicationRootState`.

### Asynchronous flow: the repository search

```mermaid
sequenceDiagram
  actor User
  participant Home as HomePage
  participant Store as Redux store
  participant Saga as home saga
  participant API as GitHub REST API

  User->>Home: types a username
  Home->>Store: changeUsername(value)
  User->>Home: submits the form
  Home->>Store: loadRepos()
  Store->>Saga: LOAD_REPOS, handled with takeLatest
  Saga->>Store: select(makeSelectUsername)
  Saga->>API: GET /users/:username/repos
  alt request succeeds
    API-->>Saga: repositories as JSON
    Saga->>Store: reposLoaded(repos, username)
  else request fails
    Saga->>Store: repoLoadingError(error)
  end
  Store-->>Home: useSelector gives loading, error, repos
```

`takeLatest` cancels an in-flight request when a new search starts. The HTTP call goes through [`app/utils/request.ts`](app/utils/request.ts), a `fetch` wrapper that throws a typed `ResponseError` for any status outside 2xx and returns `null` for 204/205 responses.

### Type-safe actions and state

Action creators are plain functions. Their union type is derived from them rather than declared by hand ([`app/containers/App/actions.ts`](app/containers/App/actions.ts), [`types.ts`](app/containers/App/types.ts)):

```ts
// actions.ts
export const loadRepos = () => action(ActionTypes.LOAD_REPOS);
export const reposLoaded = (repos: Repo[], username: string) =>
  action(ActionTypes.LOAD_REPOS_SUCCESS, { repos, username });

// types.ts
type AppActions = ActionType<typeof actions>; // discriminated union of all actions
```

Each reducer takes `(state: ContainerState, action: ContainerActions)`, so `switch (action.type)` narrows `action.payload` in each branch. All state slices are combined into `ApplicationRootState` ([`app/types/index.ts`](app/types/index.ts)), and selectors are typed against it. State interfaces use `readonly` fields for compile-time immutability; the upstream port removed Immer ([rationale](docs/general/key-notes.md#immer)).

### Lazy-loaded routes

[`app/utils/loadable.tsx`](app/utils/loadable.tsx) wraps `React.lazy` and `Suspense` in a typed helper. Each page exports a `Loadable.tsx` that uses it, which gives webpack a split point. The pages show `LoadingIndicator` while their chunk loads.

### Internationalization

[`LanguageProvider`](app/containers/LanguageProvider/index.tsx) passes the current locale from Redux to react-intl's `IntlProvider`. [`LocaleToggle`](app/containers/LocaleToggle/index.tsx) dispatches `changeLocale`. English and German translations live in [`app/translations/`](app/translations). Any key missing from a non-default locale falls back to English ([`app/i18n.ts`](app/i18n.ts)). `npm run extract-intl` collects message descriptors from the source into the translation files.

## Key Features

- **Demo application.** GitHub repository search (home page), a features overview page, a 404 page, a shared header and footer, and an English/German language switcher.
- **Route-level code splitting** with loading fallbacks, plus runtime injection of reducers and sagas.
- **Typed Redux layer** built on typesafe-actions, `readonly` state interfaces and a root state type.
- **Hot reloading in development** of components (react-hot-loader), reducers and translation files.
- **Production build.** Content-hashed filenames, a separate vendor chunk for each npm package, Terser minification, `.gz` copies of larger assets (compression-webpack-plugin), and a minified `index.html`. The production Express server compresses its responses with the `compression` middleware.
- **Offline support and installability.** A service worker from offline-plugin (registered only in production) and a generated web app manifest with icons.
- **SEO and head management** per page with react-helmet-async.
- **Scaffolding.** `npm run generate` creates components, containers (with optional reducer, saga, selectors, messages, types and tests) and languages from Handlebars templates.
- **Starting a new project.** `npm run clean` removes the demo and installs a minimal skeleton from [`internals/templates/`](internals/templates).
- **Deployment configs** for Apache ([`app/.htaccess`](app/.htaccess)) and nginx ([`app/.nginx.conf`](app/.nginx.conf)).

## Project Structure

```text
.
├── app/                    # Application source
│   ├── app.tsx             # Entry point: polyfills, providers, i18n bootstrap, service worker
│   ├── configureStore.ts   # Store, middleware, injector enhancer, DevTools
│   ├── reducers.ts         # Root reducer factory
│   ├── i18n.ts, locales.ts # react-intl setup and supported locales
│   ├── components/         # Presentational components (each with tests/)
│   ├── containers/         # Pages and stateful features (App, HomePage, FeaturePage,
│   │                       #   LanguageProvider, LocaleToggle, NotFoundPage, RepoListItem)
│   ├── styles/             # Typed styled-components re-export and theme interface
│   ├── translations/       # en.json, de.json
│   ├── types/              # ApplicationRootState, store and injector types
│   └── utils/              # request (fetch wrapper), loadable, history, typed injector hooks
├── internals/
│   ├── webpack/            # Shared, development and production webpack configs
│   ├── generators/         # Plop generators and Handlebars templates
│   ├── scripts/            # setup, clean, analyze, extract-intl helpers
│   ├── templates/          # Minimal app skeleton used by `npm run clean`
│   ├── testing/            # Jest setup
│   └── mocks/              # Jest mocks for CSS and image imports
├── server/                 # Express server: dev middleware or static production build
├── docs/                   # TypeScript-specific notes and code samples
├── jest.config.js
├── tsconfig.json
├── babel.config.js
├── .eslintrc.js, .prettierrc, .stylelintrc
└── .travis.yml, appveyor.yml   # CI configuration from the original project (inactive)
```

## Installation and Setup

### Requirements

- The `engines` field in `package.json` requires **Node.js ≥ 10.13.0** and **npm ≥ 6.4.1**. `.nvmrc` pins `lts/dubnium` (Node 10).
- The original CI ran on the current and LTS Node releases of early 2020. The project was written before Node 17 and was never updated for it.

### Results on a current Node release

Checked on Node 22.19.0 and npm 10.9.3 (Windows 11, December 2026), using a clean `npm ci` from the committed lockfile:

| Step | Result |
| --- | --- |
| `npm ci` | ✅ Installs 2,249 packages (about 6 minutes), with deprecation warnings for `core-js@2`. The image-optimizer binaries install correctly. |
| `npm run typecheck` | ✅ Passes |
| Jest (`npx cross-env NODE_ENV=test jest --coverage`) | ✅ 70 suites, 212 tests and 32 snapshots pass; coverage meets the thresholds |
| `npm run build` | ❌ Fails inside offline-plugin's loader (`callback(): The callback was already called`) |
| `npm run build` with `NODE_OPTIONS=--openssl-legacy-provider` | ✅ Builds successfully into `build/` |
| `npm run lint:eslint` | ❌ Crashes: `eslint-import-resolver-webpack` looks for the webpack config in the wrong folder |
| `npm run lint:css` | ❌ On Windows the quoted file pattern matches no files |
| `npm test` | ❌ Stops at the `pretest` lint step because of the two lint failures above |
| `npm start`, `npm run start:prod` | Not tested |

### Steps

```bash
git clone https://github.com/nicobaluyut1999/react-boilerplate-typescript.git
cd react-boilerplate-typescript
npm ci
```

Use `npm ci` rather than `npm install` or `npm run setup`. `npm ci` installs exactly what the lockfile lists. With npm 7 or later, `npm install` rewrites the version-1 lockfile, and `npm run setup` also offers to replace the `.git` folder with a new repository.

On Node 17 or later, webpack 4 needs OpenSSL's legacy provider. Set it in the shell before building or starting the server:

```bash
# macOS / Linux
export NODE_OPTIONS=--openssl-legacy-provider
```

```powershell
# Windows PowerShell
$env:NODE_OPTIONS = "--openssl-legacy-provider"
```

Then:

```bash
npm start                      # development server on http://localhost:3000 (change with PORT or --port)
npm run build                  # production bundle in build/
npm run start:prod             # serve build/ with Express
npx cross-env NODE_ENV=test jest --coverage   # run the tests without the pretest lint step
```

Alternatively, use Node 16 or earlier through [nvm](https://github.com/nvm-sh/nvm) or [nvm-windows](https://github.com/coreybutler/nvm-windows); those versions don't need the OpenSSL flag. This wasn't tested here, and Node 16 itself is no longer supported.

## Development Commands

All scripts are defined in [`package.json`](package.json).

| Command | What it does |
| --- | --- |
| `npm start` | Starts the Express development server with hot reloading on `http://localhost:3000` |
| `npm run start:tunnel` | Same, plus a public ngrok tunnel URL |
| `npm run build` | Production webpack build into `build/` (`prebuild` empties `build/` first) |
| `npm run start:prod` | Serves the existing `build/` folder with Express in production mode |
| `npm run start:production` | Runs `npm run test`, then `build`, then `start:prod` |
| `npm test` | Jest with coverage. The `pretest` hook first removes `coverage/` and runs `npm run lint` |
| `npm run test:watch` | Jest in watch mode |
| `npm run lint` | `typecheck`, then stylelint, then ESLint (quiet) |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint:eslint` / `lint:eslint:fix` | ESLint over `.ts`, `.tsx`, `.js` and `.jsx` files, optionally with auto-fix |
| `npm run lint:css` | stylelint over styled-components in `app/` |
| `npm run prettify -- <files>` | Formats the given files with Prettier |
| `npm run generate` | Plop generators for components, containers and languages |
| `npm run extract-intl` | Extracts react-intl messages into `app/translations/*.json` |
| `npm run analyze` | Writes webpack stats to `stats.json` for bundle analysis |
| `npm run setup` | Offers to replace the cloned Git history with a new repository, checks Node/npm versions, runs `npm install`, then deletes its own script |
| `npm run clean` | Removes the demo app and installs the minimal skeleton (cannot be undone) |
| `npm run clean:all` | Deletes `stats.json`, `coverage/` and `build/` |
| `npm run coveralls` | Uploads `coverage/lcov.info` to Coveralls |

## Testing and Code Quality

- **Test runner.** Jest 25 uses the `ts-jest/presets/js-with-babel` preset and the TypeScript config. Imports are resolved from `app/`, as in webpack, and CSS and image imports are mocked.
- **Test files.** There are 70 test files under `tests/` folders. They cover components (React Testing Library and `react-test-renderer` snapshots), styled-components (`jest-styled-components`), action creators, reducers, selectors, the store, i18n, the `request` and `loadable` utilities, and sagas. Sagas are tested by stepping through the generator and checking the effects it yields:

  ```ts
  const gen = getRepos();
  gen.next();          // select(makeSelectUsername())
  gen.next(username);  // call(request, url)
  expect(gen.next(repos).value).toEqual(put(reposLoaded(repos, username)));
  ```

- **Coverage requirements.** [`jest.config.js`](jest.config.js) fails the run if coverage drops below **98%** statements, **91%** branches, **98%** functions or **98%** lines. The entry file, global styles and `Loadable` wrappers are excluded from coverage. A run on Node 22 (December 2026) passed all 212 tests with 99.61% statements, 95.65% branches, 98.63% functions and 99.6% lines covered.
- **Static checks.** `tsc --noEmit`; ESLint with `airbnb-typescript`, `react-hooks`, `jsx-a11y` and `redux-saga` rules, with Prettier integrated as a lint rule; stylelint for CSS inside styled-components.
- **Formatting.** Prettier: single quotes, trailing commas, 80-column lines.
- **Pre-commit hook.** husky runs lint-staged (ESLint auto-fix on staged scripts, Prettier on staged Markdown and JSON) and then a full `typecheck`.
- **CI.** [`.travis.yml`](.travis.yml) and [`appveyor.yml`](appveyor.yml) are kept from the original project. They pointed at the upstream repository's CI accounts and do not run for this copy.

## Engineering Decisions

| Decision | Benefit | Trade-off |
| --- | --- | --- |
| Redux-Saga for side effects | Async flows are declarative and testable without mocking `fetch`; `takeLatest` makes cancellation simple | More indirection and boilerplate than thunks or plain hooks |
| Adding reducers and sagas when a route loads (redux-injectors) | Feature code stays in the route's chunk; the root reducer only holds global state | `ApplicationRootState` lists every slice up front, so selectors must handle slices that haven't been added yet (for example `state.home \|\| initialState`) |
| typesafe-actions with derived union types | One source of truth for action shapes; reducers narrow payloads automatically | Adds a library dependency; newer Redux Toolkit makes this pattern unnecessary |
| `readonly` interfaces instead of Immer | No runtime cost and simpler typing | Immutability is only enforced at compile time; reducers must copy state by hand |
| ts-loader (`transpileOnly`) → Babel, with type checking in a separate process | Fast rebuilds; Babel handles browser targets and plugins (styled-components, lodash, react-intl) | Two compilers to configure; type errors appear apart from the bundle output |
| Router state stored in Redux (connected-react-router) | Navigation can be dispatched as actions and appears in DevTools | Ties the app to React Router 5; the library is no longer maintained |
| Typed re-export of styled-components | Theme props are typed across the app | Code must import from `styles/styled-components`, never from `styled-components` directly ([details](docs/general/key-notes.md#styled-components)) |
| Express server for both development and production | One entry point; response compression; optional tunnel | Extra server code compared with webpack-dev-server or a static host |
| `strict` mode with `noImplicitAny` and `strictFunctionTypes` turned off | Easier to adopt and to write generator templates | Allows implicit `any`; upstream documents this as "NOT a super strictly typed code" |

## Known Limitations

**Maintenance**

- The upstream project is archived. This copy receives no dependency or security updates, and `npm ci` installs packages whose known security issues have not been fixed.

**Outdated dependencies**

| Dependency | Version here | Status |
| --- | --- | --- |
| React | 16.13 | Several major versions behind; no concurrent features |
| react-hot-loader | 4.12 | Replaced by React Fast Refresh |
| connected-react-router | 6.8 | Unmaintained; incompatible with React Router 6 and later |
| React Router | 5.1 | Superseded by 6 and 7, which have a different API |
| react-intl | 2.9 | Uses `addLocaleData`, which was removed in later majors |
| TypeScript | 3.8 | Lacks many newer language and type features |
| webpack | 4.42 | Needs `--openssl-legacy-provider` on Node 17+ |
| Jest / ts-jest | 25 | Several major versions behind |
| offline-plugin | 5.0 | Its AppCache fallback no longer exists in browsers; only the service worker part applies |
| `core-js` 2 (transitive) | 2.6 | Deprecated |

**Tooling and environment**

- The build and the linters fail on Node 22 without workarounds (see the [results table](#results-on-a-current-node-release)). The ESLint crash and the quoted `lint:css` pattern also make `npm test` fail, because `pretest` runs the linters first.
- `.travis.yml` and `appveyor.yml` target the original project's CI accounts, and travis-ci.org has shut down. This copy has no working CI.
- `package-lock.json` uses lockfile version 1 and still names the package `react-boilerplate@4.0.0`.
- `npm run start:tunnel` uses ngrok 3.2, which may not work with current ngrok accounts (not tested).

**Code**

- `noImplicitAny` and `strictFunctionTypes` are turned off, and the store and injector types use `any` in places.
- The demo calls GitHub's unauthenticated REST API, which allows only a small number of requests per hour per IP address. The username is put into the URL without `encodeURIComponent`.
- `request()` declares the return type `Promise<{} | { err: ResponseError }>`, but on failure it actually throws.
- `HomePage` runs its initial-load `useEffect` with an empty dependency list, which the React hooks lint rule flags.
- There is no backend. `server/` only serves the frontend; API routes would have to be added to it (see the comment in [`server/index.js`](server/index.js)).

## Project Maintenance and Attribution

- **Original project.** [react-boilerplate](https://github.com/react-boilerplate/react-boilerplate) was created by [Max Stoiber](https://github.com/mxstbr) and developed by its community. Its last release is v4.0.0 (April 2019).
- **TypeScript port.** [react-boilerplate/react-boilerplate-typescript](https://github.com/react-boilerplate/react-boilerplate-typescript) was maintained by [Can Sahin](https://github.com/Can-Sahin), with contributions from [Gray Strider](https://github.com/GrayStrider) and [Rajat Kanti Nandi](https://github.com/rajatkantinandi) (see [`.all-contributorsrc`](.all-contributorsrc)). It brought the boilerplate's features to TypeScript and released v4.1.0 before being archived in April 2020. Its typing approach follows [react-redux-typescript-guide](https://github.com/piotrwitek/react-redux-typescript-guide).
- **This repository.** [nicobaluyut1999/react-boilerplate-typescript](https://github.com/nicobaluyut1999/react-boilerplate-typescript) is a copy of that final release, maintained by [Nico Baluyut](https://github.com/nicobaluyut1999). Its application code, build configuration and tests are unchanged from upstream's last commit (`REPO MOVED`, 2020-04-25) and are the upstream authors' work. Later changes are limited to documentation (this README, [`docs/`](docs/README.md) and the contributing guidelines) and project metadata (`package.json` and the GitHub templates). For the authoritative commit history and contributor credits, see the upstream repository.

Further documentation:

- [TypeScript notes and differences from the JavaScript version](docs/general/key-notes.md)
- [TypeScript code samples](docs/general/code-samples.md) (constants, actions, selectors, reducers, components)
- [Original react-boilerplate documentation](https://github.com/react-boilerplate/react-boilerplate/tree/master/docs)

## License

This project is licensed under the MIT license, Copyright (c) 2019 Maximilian Stoiber. For more information see [`LICENSE.md`](LICENSE.md).
