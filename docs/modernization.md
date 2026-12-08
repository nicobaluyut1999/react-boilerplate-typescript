# Modernization Roadmap

> [!NOTE]
> **This is advice only. None of it has been done.** The repository still runs the 2020 stack described elsewhere in these docs. This page gives a realistic order of upgrades, why each one is worth doing, and what can go wrong. Check current release notes before following it: library APIs and version requirements change over time.

- [Starting point](#starting-point)
- [Upgrade in place or start fresh?](#upgrade-in-place-or-start-fresh)
- [Recommended order](#recommended-order)
- [Phase 0: Baseline and safety net](#phase-0-baseline-and-safety-net)
- [Phase 1: TypeScript and linting](#phase-1-typescript-and-linting)
- [Build: webpack 4 to Vite](#build-webpack-4-to-vite)
- [Testing](#testing)
- [React 16 to 18 and 19](#react-16-to-18-and-19)
- [Routing: React Router 5 to 6/7](#routing-react-router-5-to-67)
- [State: Redux Toolkit](#state-redux-toolkit)
- [Internationalization, styling and smaller packages](#internationalization-styling-and-smaller-packages)
- [Security and maintenance](#security-and-maintenance)
- [Risk summary](#risk-summary)

## Starting point

File counts come from searching the repository (`app/`, `internals/templates/`, `internals/generators/`, `server/`). "App" counts exclude tests.

| Area | Current | Status | Files using it (app / total) |
| --- | --- | --- | --- |
| React | 16.13 (`ReactDOM.render`) | Several major versions behind | 1 / 2 (`ReactDOM.render`) |
| Hot reloading | react-hot-loader 4.12, `@hot-loader/react-dom` | Replaced by React Fast Refresh | 1 / 2 |
| TypeScript | 3.8 | Lacks newer type-system features; modern `@types` packages need newer compilers | All |
| Bundler | webpack 4.42, ts-loader, Babel 7.9 | Needs the OpenSSL legacy flag on Node 17+ | Config only |
| Routing | React Router 5.1 + connected-react-router 6.8 | connected-react-router is unmaintained and incompatible with React Router 6+ | 4 / 9 (connected-react-router) |
| State | Redux 4, typesafe-actions 5, redux-injectors 1.3 | Works, but Redux Toolkit is now the standard way to write Redux | 6 / 15 (typesafe-actions), 4 / 8 (redux-injectors) |
| Side effects | redux-saga 1.1 | Still usable; the RTK Query and listener middleware alternatives are lighter | 3 / 8 |
| i18n | react-intl 2.9 (`addLocaleData`, `any` stubs) | Many majors behind; current versions ship their own types | 16 / 42 |
| Styling | styled-components 4.3 + `@types/styled-components` | v6 ships its own types and changes prop forwarding | 35 / 44 |
| Offline | offline-plugin 5.0 | Unmaintained; Workbox is the standard tool | 1 / 2 |
| Tests | Jest 25, RTL 10, jest-dom 5 | Several majors behind | 70 test files |
| Lint | ESLint 6, typescript-eslint 2, airbnb-typescript 7, stylelint 13 with a processor | Old config format; currently broken (see [troubleshooting](troubleshooting.md#eslint-crashes-with-error-resolving-webpackconfig)) | Config only |
| Git hooks | husky 4, lint-staged 10 | husky 5+ changed how hooks are configured | Config only |

## Upgrade in place or start fresh?

The application code is small (89 non-test TypeScript files in `app/`, many of them one-line styled-components), but almost every library under it needs a major upgrade, and several of those upgrades change how the code is structured.

| Approach | Fits when | Trade-off |
| --- | --- | --- |
| **Upgrade in place**, one phase at a time | You want to keep the history, the generators and the test suite, or to show how the migration was done | More steps and intermediate states, and each phase needs the app working again before the next |
| **New project, port the features** (for example a current Vite React TypeScript template with Redux Toolkit and React Router) | The goal is a modern codebase rather than this one | Fast to reach a modern baseline, but the generators, the injection setup and the existing tests are lost or have to be rewritten |

Don't use the upstream successor, [react-boilerplate-cra-template](https://github.com/react-boilerplate/react-boilerplate-cra-template), as a modern base. It is built on Create React App, which the React team deprecated in 2025.

The rest of this page assumes **upgrading in place**.

## Recommended order

```mermaid
flowchart TD
  P0["Phase 0<br/>Baseline: CI, working lint, Node pin"] --> P1["Phase 1<br/>TypeScript 5 + ESLint/typescript-eslint"]
  P1 --> B["Build: Vite<br/>(removes react-hot-loader, offline-plugin)"]
  B --> T["Testing: Vitest + current RTL/jest-dom"]
  B --> R18["React 18 (then 19)"]
  T --> R18
  R18 --> RR["React Router 6/7<br/>(remove connected-react-router)"]
  R18 --> RTK["Redux Toolkit 2 + React-Redux 9"]
  RR --> RTK
  P1 --> I18N["react-intl current"]
  R18 --> SC["styled-components 6"]
```

Why this order:

- **TypeScript first.** Current `@types/react` and most current libraries ship type declarations that TypeScript 3.8 can't parse.
- **Build before React 18.** react-hot-loader is tied to webpack and doesn't support React 18's root API. Replacing it is part of the bundler migration.
- **React 18 before Redux Toolkit 2 and React Router 7.** RTK 2 goes with React-Redux 9, which needs React 18. React Router 7 also needs React 18. React Router 6 works with React 16.8+, so routing can move earlier if that's more convenient.
- **Routing before or with Redux Toolkit.** Router state is currently stored in Redux. Take it out of Redux before restructuring the store, so the two changes don't happen together.

## Phase 0: Baseline and safety net

**Goal:** be able to tell whether a change broke something.

1. **Fix the lint toolchain** using the findings in [troubleshooting.md](troubleshooting.md): the webpack import resolver crash, Prettier's line endings on Windows, and the `lint:css` quoting. Until then, `npm test` and the pre-commit hook can't pass.
2. **Add CI** (for example GitHub Actions) that runs `npm ci`, the type check, the linters, the tests and the build on a pinned Node LTS release, with `NODE_OPTIONS=--openssl-legacy-provider` while webpack 4 remains. Remove or replace `.travis.yml` and `appveyor.yml`.
3. **Update `.nvmrc` and `engines`** to the Node version CI actually uses.
4. **Save a baseline:** coverage (see [testing.md](testing.md#last-recorded-run)) and `npm run analyze` output for bundle size.

**Risk:** low. Only tooling and config change.

## Phase 1: TypeScript and linting

**Steps:**

- Upgrade `typescript` to a current 5.x release, together with `ts-jest`, `ts-loader`, `fork-ts-checker-webpack-plugin` and `@typescript-eslint/*`. Tools that are pinned to TypeScript 3.x will break if upgraded on their own.
- Move ESLint to a current version with flat config. `eslint-config-airbnb-typescript` 7 targets ESLint 6/7; check its maintenance status before choosing it again, or switch to `typescript-eslint`'s recommended configs.
- Replace `stylelint-processor-styled-components` (processors are deprecated in recent stylelint) with a custom syntax such as `postcss-styled-syntax`.
- Then, gradually: turn on `noImplicitAny` and `strictFunctionTypes`, and replace `export { ContainerState }`-style type re-exports with `export type { … }` (available since TypeScript 3.8).

**Benefits.** Modern type declarations can be used, the editor works better, and the typing gaps listed in [key-notes.md](general/key-notes.md#strictness-and-known-typing-gaps) can be fixed.

**Risks.** Newer compilers are stricter, so expect new errors, especially in untyped components and generator templates. TypeScript 5 also deprecates some old compiler options.

## Build: webpack 4 to Vite

**What changes:**

| Current mechanism | Vite equivalent | Notes |
| --- | --- | --- |
| Express dev server + webpack-dev/hot middleware | `vite` dev server | `server/` is no longer needed for development. Keep it, or replace it, only if you still want to serve production from Express. |
| react-hot-loader, `hot(App)`, `@hot-loader/react-dom` alias | `@vitejs/plugin-react` (Fast Refresh) | Remove `hot()` from [`containers/App/index.tsx`](../app/containers/App/index.tsx), and the Babel plugin |
| `module.hot.accept` for i18n and reducers | `import.meta.hot` | 2 files in `app/` |
| `baseUrl: ./app` imports | `resolve.alias` or `vite-tsconfig-paths` | Imports such as `'containers/App'` keep working |
| Inline `file-loader?…!` imports (favicon, `.htaccess`) | Vite's `public/` folder | 1 file (`app.tsx`) |
| `process.env.NODE_ENV` in app code | `import.meta.env.MODE` / `import.meta.env.PROD` | Review the 2 files in `app/` |
| offline-plugin + webpack-pwa-manifest | `vite-plugin-pwa` (Workbox) | Recreate the network-first strategy and cache rules on purpose; don't copy them blindly |
| compression-webpack-plugin | A Vite compression plugin, or compression at the CDN/server | Optional |
| image-webpack-loader | A Vite image plugin, or no build-time optimization | Removes the native-binary problems |
| fork-ts-checker | `tsc --noEmit` in CI and in the editor, optionally `vite-plugin-checker` | Vite only strips types; it doesn't check them |
| `index.html` with HtmlWebpackPlugin | Root `index.html` with `<script type="module" src="/app/app.tsx">` | Move the font `<link>`s and meta tags across |

**Benefits.** No OpenSSL flag. Much faster dev server start and HMR. Fewer than half the build dependencies. ES module output.

**Risks:**

- **Generators and tooling.** The plop generators and `internals/scripts/` assume this folder layout. `npm run clean` and `extract-intl` need checking afterwards.
- **IE11.** Vite targets modern browsers. Dropping IE11 also removes the need for `react-app-polyfill/ie11` and the `intl` polyfill, but confirm nobody still needs them.
- **Chunk names change,** and with them the service worker's cache list.

## Testing

**Two routes:**

- **Vitest** (recommended alongside Vite). It is mostly Jest-compatible (`vi.fn`, `vi.mock`), reads the Vite config so aliases work without duplication, and needs `environment: 'jsdom'` (or `happy-dom`).
- **Stay on Jest** and upgrade it. From Jest 27 onwards, the default test environment is `node`. [`jest.config.js`](../jest.config.js) doesn't set `testEnvironment`, so set `testEnvironment: 'jsdom'` and, from Jest 28, install `jest-environment-jsdom`.

**Changes in either case:**

- **jest-dom 6:** `@testing-library/jest-dom/extend-expect` no longer exists; import `@testing-library/jest-dom` (or `/vitest`) instead.
- **React Testing Library:** upgrade to a release that matches the React version. Prefer `@testing-library/user-event` over `fireEvent`, and remove the explicit `cleanup` calls.
- **Async style:** replace `done` callbacks in [`request.test.ts`](../app/utils/tests/request.test.ts) with `async`/`await`.
- **Saga tests:** consider `redux-saga-test-plan`, which checks behavior rather than effect order, or rewrite them when the sagas are replaced (see [State](#state-redux-toolkit)).
- **Snapshots will change** where styled-components or React output changes. Review them rather than updating them all at once.

**Risk:** medium. There are 70 test files, many with snapshots. Mocking APIs (`jest.mock` vs `vi.mock`) and hoisting work slightly differently.

## React 16 to 18 and 19

**React 18:**

- Replace `ReactDOM.render` with `createRoot(...).render(...)` in [`app/app.tsx`](../app/app.tsx). The `module.hot` re-render block goes away with Vite.
- Update `@types/react` and `@types/react-dom`. In React 18's types, `React.FC` no longer adds `children` automatically. This codebase doesn't use `React.FC` and already declares `children` in its props, so little should change.
- `<StrictMode>` runs effects twice in development. Effects that dispatch, such as `HomePage`'s initial load, should cope with running twice.
- Check the peer-dependency ranges of `react-helmet-async`, `react-redux`, `react-intl` and `styled-components`, and upgrade them together.

**React 19** (after 18 is stable): `ReactDOM.render` and string refs are removed, `propTypes` are ignored, and the newer JSX transform is required. `babel-plugin-transform-react-remove-prop-types` is then unnecessary. Review the inline-elements and constant-elements transforms too, because they were designed for the classic JSX runtime. Vite's React plugin doesn't use them.

**Benefits.** Concurrent rendering, automatic batching, and compatibility with current libraries.

**Risks.** Libraries with strict peer-dependency ranges. Behavior changes from automatic batching and from StrictMode double-invoking effects.

## Routing: React Router 5 to 6/7

**Steps:**

1. **Remove connected-react-router:**
   - `ConnectedRouter` in `app.tsx` → `BrowserRouter` (or a data router).
   - Remove `connectRouter(history)` from [`reducers.ts`](../app/reducers.ts) and `routerMiddleware` from [`configureStore.ts`](../app/configureStore.ts).
   - Remove `router: RouterState` from `ApplicationRootState`, and `makeSelectLocation`, which is only used in tests.
2. **Change the routes:**
   - `<Switch>` → `<Routes>`, `component={X}` → `element={<X />}`, and remove `exact`.
   - `NotFoundPage` becomes `path="*"`.
   - Read route parameters with `useParams` instead of `RouteComponentProps`.
3. **Navigation from sagas.** Nothing here does this today. If it's needed later, pass a navigate function in, or use [redux-first-history](https://github.com/salvoravida/redux-first-history) to keep history in Redux.

**Benefits.** A supported router, nested routes and data loading APIs, and less Redux boilerplate.

**Risks:** low for this app (three routes and two `HeaderLink`s). React Router 7 needs React 18 and works best with its framework or data-router mode, so decide how far to take it.

## State: Redux Toolkit

**Steps:**

| Current | Redux Toolkit |
| --- | --- |
| `createStore` + `compose`/`composeWithDevTools` + `applyMiddleware` | `configureStore` (DevTools and checks included) |
| `enum` constants, `action()` creators, hand-written reducers, `ActionType<typeof actions>` | `createSlice` (actions and reducer generated together; Immer allows "mutating" syntax) |
| `readonly` interfaces for immutability | Development-mode immutability and serializability checks |
| redux-injectors + `ApplicationRootState` listing every slice | `combineSlices(...).inject(slice)` (RTK 2) with lazy-loaded slices and inferred `RootState` |
| reselect 4 factories | `createSelector` (re-exported from reselect 5); slice `selectors` |
| redux-saga + `request()` for the GitHub fetch | **RTK Query** (`createApi`) for data fetching; `createListenerMiddleware` for other side effects. Keeping redux-saga is also an option; it works with RTK. |

**Benefits.**

- **Much less code per feature.** A container's `constants.ts`, `actions.ts`, `reducer.ts` and most of `types.ts` collapse into one slice.
- **Built-in checks.** The serializability check would flag the `Error` objects currently stored in `state.global.error`.
- **Request handling.** RTK Query handles caching, de-duplicating and loading/error states for the repository search.

**Risks:**

- **Biggest change to how the code is written.** It touches every container, the generators (`internals/generators/container/*.hbs`), the clean-project templates, and most Redux tests.
- **Reverses an earlier decision.** It brings back Immer, which this port deliberately removed (see [key-notes.md](general/key-notes.md#immer)). Explain the change in your commit history.
- **Version requirements.** React-Redux 9 needs React 18. RTK 1.9 works with React-Redux 7/8 if you need to adopt it earlier.
- **Do it one feature at a time.** Migrate `HomePage` and `App` (the repos state) first, keep both styles side by side for a while, and port the tests as you go.

## Internationalization, styling and smaller packages

| Package | Recommendation | Notes |
| --- | --- | --- |
| react-intl 2.9 | Upgrade to a current release | Remove `addLocaleData` and the locale-data imports from [`i18n.ts`](../app/i18n.ts) (newer versions use the browser's `Intl`). Delete [`app/types/react-intl.d.ts`](../app/types/react-intl.d.ts) to get real types. Replace `babel-plugin-react-intl` and `extract-intl.js` with `@formatjs/cli`. Message descriptors (`defineMessages`) carry over. |
| styled-components 4.3 | Upgrade to v6 | Remove `@types/styled-components` and the `ThemedStyledComponentsModule` cast; use `DefaultTheme` module augmentation instead. v6 no longer filters unknown props before they reach the DOM, so use transient `$props` or `shouldForwardProp`. Expect styled-component snapshot changes and some `should not adopt an invalid attribute` test failures. |
| sanitize.css 11 | Upgrade or keep | Small CSS reset; low risk |
| fontfaceobserver | Consider CSS `font-display: swap` | Removes some JavaScript |
| react-app-polyfill/ie11, `intl` | Remove if IE11 and very old browsers are dropped | Makes the bundle smaller |
| `lodash`, `hoist-non-react-statics` | Remove from `dependencies` | Never imported in `app/` (`lodash` is only targeted by a Babel plugin) |
| husky 4, lint-staged 10 | Upgrade | husky 5+ uses a `.husky/` folder instead of `package.json` config. lint-staged no longer needs `git add` in tasks. |
| ngrok 3.2 | Remove, or replace with the current ngrok agent or another tunnel | Optional dev feature |
| coveralls | Remove, or replace with the CI's coverage reporting | The upstream Coveralls setup no longer applies |

## Security and maintenance

- **Current exposure.** On 2026-12-07, `npm audit` reported **220 known vulnerabilities** in the installed dependency tree (27 critical, 84 high, 100 moderate, 9 low) across 2,320 packages. Most packages are development and build tools (2,193 dev against 128 production), but don't assume a finding is harmless without reading it.
- **`npm audit fix --force` is not a substitute for the phases above.** It makes major-version jumps without checking compatibility and can break the build.
- **Running it unchanged.** If the project has to run as it is, keep it off public networks, or at least serve only the static `build/` output from a maintained web server rather than the Express server.
- **After modernizing:**
  - Enable automated dependency updates (Dependabot or Renovate) and run `npm audit` in CI.
  - Pin Node to an LTS release.
  - Delete the leftover CI configs.
- **Keep the history honest.** Record each phase in a separate commit or pull request, and keep the upstream attribution and MIT notice in [LICENSE.md](../LICENSE.md).

## Risk summary

| Change | Size | Main risk | Prerequisite |
| --- | --- | --- | --- |
| Phase 0 baseline | Small | None significant | — |
| TypeScript 5 + lint | Medium | New strictness errors | Phase 0 |
| webpack → Vite | Medium–large | Hot reloading, PWA and asset handling must be rebuilt; generators | TypeScript upgrade |
| Jest → Vitest (or Jest upgrade) | Medium | 70 files, snapshot churn | Vite (for Vitest) |
| React 18 / 19 | Medium | Peer-dependency conflicts, StrictMode behavior | Vite (react-hot-loader removed), current RTL |
| React Router 6/7 | Small | Small route surface here; React Router 7 needs React 18 | React 18 for React Router 7 |
| Redux Toolkit 2 | Large | Rewrites all state code, generators and tests | React 18 (React-Redux 9), router out of Redux |
| react-intl, styled-components 6 | Medium | Snapshot and prop-forwarding changes | TypeScript upgrade; React 18 for some versions |
