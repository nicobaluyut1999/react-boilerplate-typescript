# Key Notes: TypeScript Decisions and Differences

This page explains the TypeScript-specific decisions in this port, how they differ from the original JavaScript react-boilerplate (v4.0.0), and what their limits are. Notes marked **Legacy** describe how the pinned 2020 dependencies work. Modern equivalents are listed at the end and covered in detail in [modernization.md](../modernization.md).

- [Module resolution and import paths](#module-resolution-and-import-paths)
- [Styled Components](#styled-components)
- [CSS Modules](#css-modules)
- [Immer](#immer)
- [Typed Redux with typesafe-actions](#typed-redux-with-typesafe-actions)
- [Compilation: TypeScript, Babel and webpack](#compilation-typescript-babel-and-webpack)
- [Strictness and known typing gaps](#strictness-and-known-typing-gaps)
- [Differences from the JavaScript boilerplate](#differences-from-the-javascript-boilerplate)
- [Legacy patterns and modern equivalents](#legacy-patterns-and-modern-equivalents)

## Module resolution and import paths

Code imports modules relative to `app/`, for example `import H2 from 'components/H2'` or `import { ApplicationRootState } from 'types'`. Four tools have to agree on that, and each one is configured separately:

| Tool | Setting |
| --- | --- |
| TypeScript | `"baseUrl": "./app"` in [`tsconfig.json`](../../tsconfig.json) |
| webpack | `resolve.modules: ['node_modules', 'app']` in [`internals/webpack/webpack.base.babel.js`](../../internals/webpack/webpack.base.babel.js) |
| Jest | `moduleDirectories: ['node_modules', 'app']` in [`jest.config.js`](../../jest.config.js) |
| ESLint | the `import/resolver` settings in [`.eslintrc.js`](../../.eslintrc.js) (webpack resolver plus `eslint-import-resolver-typescript`) |

If you add a top-level folder under `app/`, it can be imported the same way with no further configuration. If you want an import path outside `app/`, you have to change all four settings.

A side effect: avoid giving a folder in `app/` the same name as an npm package (such as `redux` or `history`). webpack and Jest search `node_modules` first, so they would load the package. TypeScript checks the `baseUrl` folder first, so it would type-check against your folder. The code can compile and still load a different module at runtime.

## Styled Components

**Import `styled`, `css`, `createGlobalStyle`, `keyframes` and `ThemeProvider` from `styles/styled-components`, never from `styled-components` directly.**

[`app/styles/styled-components.ts`](../../app/styles/styled-components.ts) re-exports the library cast to `ThemedStyledComponentsModule<IThemeInterface>` (the typing API of `@types/styled-components` 4.1). This makes `props.theme` inside style interpolations have the type `IThemeInterface`:

```ts
// app/styles/styled-components.ts (abridged)
export interface IThemeInterface {
  primary: string;
  componentBackground: string;
  componentBackgroundSecondary: string;
}

const { default: styled, css, createGlobalStyle, keyframes, ThemeProvider } =
  styledComponents as styledComponents.ThemedStyledComponentsModule<IThemeInterface>;
```

Points to know:

- **No theme is currently provided.** The module exports a `theme` object and a typed `ThemeProvider`, but nothing in `app/` mounts a `ThemeProvider`, and no component reads `props.theme`. If you start using the theme, mount `<ThemeProvider theme={theme.default}>` near the root, for example in [`app/app.tsx`](../../app/app.tsx). Otherwise `props.theme` is an empty object at runtime even though its type says otherwise. There is a sample in [code-samples.md](code-samples.md#12-styled-components-and-theming).
- **Readable class names in development.** `babel-plugin-styled-components` runs in every environment (see [`babel.config.js`](../../babel.config.js)). The development webpack config also adds `typescript-plugin-styled-components` as a ts-loader transformer ([`internals/webpack/webpack.dev.babel.js`](../../internals/webpack/webpack.dev.babel.js)).
- **Linting.** stylelint checks the CSS inside template literals through `stylelint-processor-styled-components` ([`.stylelintrc`](../../.stylelintrc)).
- **Legacy.** styled-components 5 and later replace this cast with module augmentation of `DefaultTheme`, and v6 ships its own types, so `@types/styled-components` is no longer needed.

## CSS Modules

CSS Modules are **not configured**. All `.css` files, from `app/` and from `node_modules`, go through `style-loader` and `css-loader` as global CSS. The only stylesheet imported this way is `sanitize.css` in `app/app.tsx`; component styles use styled-components.

Earlier versions of this page suggested `typings-for-css-modules-loader` and cited line numbers in the webpack config. That loader is not a dependency of this project and has not been tested with the `css-loader` 3.4 installed here, and the line numbers had already gone stale. If you need CSS Modules, this approach uses only the loaders already installed. **It has not been tested in this repository:**

1. In [`internals/webpack/webpack.base.babel.js`](../../internals/webpack/webpack.base.babel.js), find the rule for your own CSS (`test: /\.css$/` with `exclude: /node_modules/`). Add a rule before it for `*.module.css` that enables modules, and add `exclude: /\.module\.css$/` to the existing rule:

   ```js
   {
     test: /\.module\.css$/,
     exclude: /node_modules/,
     use: ['style-loader', { loader: 'css-loader', options: { modules: true } }],
   },
   ```

2. Declare the module type, for example next to the existing image declarations in [`app/utils.d.ts`](../../app/utils.d.ts):

   ```ts
   declare module '*.module.css' {
     const classes: { readonly [className: string]: string };
     export default classes;
   }
   ```

   This types class names as plain strings, so a typo won't be caught at compile time. Generated per-file typings would catch it, but need an extra loader or build step.

3. Tests: [`jest.config.js`](../../jest.config.js) maps every stylesheet to [`internals/mocks/cssModule.js`](../../internals/mocks/cssModule.js), which exports the string `'CSS_MODULE'`. Class lookups such as `classes.button` therefore return `undefined` in tests. A proxy such as `identity-obj-proxy` (not installed) would make them return the class name instead.

## Immer

The JavaScript boilerplate v4.0.0 depends on Immer 3 and writes reducers with `produce`. **This port removed Immer.** State is kept in plain objects, and immutability is expressed with `readonly` interface fields:

```ts
// app/containers/App/types.ts
interface AppState {
  readonly loading: boolean;
  readonly error?: object | boolean;
  readonly currentUser: string;
  readonly userData: UserData;
}
```

The upstream reasoning was that typing reducers that use Immer was more complicated than it was worth. In return, reducers build every new state object by hand. For example, the `LOAD_REPOS_ERROR` case in [`app/containers/App/reducer.ts`](../../app/containers/App/reducer.ts) uses rest/spread to copy the fields it doesn't change.

**Limitations of `readonly`:**

- **Compile-time only.** Nothing freezes state at runtime, and a cast or an `any` bypasses the check completely.
- **Shallow.** `readonly repos?: Repo[]` stops the field from being reassigned but not the array from being changed. `state.userData.repos!.push(repo)` compiles. Use `ReadonlyArray<Repo>` or `readonly Repo[]` for arrays, and a deep-readonly helper type for nested objects.
- **Not a mutation detector.** Unlike Redux Toolkit's development-mode immutability check, nothing warns you if a reducer mutates state.

## Typed Redux with typesafe-actions

Redux typing follows [react-redux-typescript-guide](https://github.com/piotrwitek/react-redux-typescript-guide) with typesafe-actions 5.1:

1. **Action types** are a string `enum` with namespaced values, for example `'boilerplate/App/LOAD_REPOS'` ([`app/containers/App/constants.ts`](../../app/containers/App/constants.ts)).
2. **Action creators** call the low-level `action(type, payload?)` helper. The return type keeps the literal `type` and the payload type.
3. **The action union** comes from the module itself: `type ContainerActions = ActionType<typeof actions>`.
4. **Reducers** take `(state: ContainerState, action: ContainerActions)`. Each `case` narrows `action.payload` to the type its creator produces.
5. **The root state** is listed by hand in `ApplicationRootState` ([`app/types/index.ts`](../../app/types/index.ts)). The container generator adds new slices at the `// [INSERT NEW REDUCER KEY ABOVE]` marker.
6. **Injection keys** are checked against the root state. [`app/utils/redux-injectors.tsx`](../../app/utils/redux-injectors.tsx) wraps the library's hooks so that `key` must be a `keyof ApplicationRootState`.

There is one inconsistency: the container generator template ([`internals/generators/container/index.tsx.hbs`](../../internals/generators/container/index.tsx.hbs)) imports the hooks straight from `redux-injectors`, which skips that key check. The demo `HomePage` uses the typed wrapper.

Worked examples are in [code-samples.md](code-samples.md).

## Compilation: TypeScript, Babel and webpack

TypeScript files go through two loaders, plus a separate type checker:

```mermaid
flowchart LR
  src[".ts / .tsx"] --> ts["ts-loader<br/>transpileOnly: true<br/>target ES6, module ESNext"]
  ts --> babel["babel-loader<br/>preset-env + preset-react<br/>+ plugins"]
  babel --> bundle["webpack chunks"]
  src -.-> checker["fork-ts-checker-webpack-plugin<br/>type check in a separate process"]
```

- **ts-loader** only removes types (`transpileOnly: true`). It outputs ES2015 with ES module syntax. `module: esnext` keeps `import()` expressions intact, which webpack needs for code splitting. (webpack applies the loaders listed in `tsLoaders` from last to first, so ts-loader runs first.)
- **babel-loader** then transpiles down for browsers. `@babel/preset-env` has no `targets` and the project has no browserslist config, so Babel's defaults apply, transforming all ES2015+ syntax. On top of that it adds `react-hot-loader/babel`, `babel-plugin-styled-components` and the class-properties and dynamic-import plugins. Production adds lodash import optimization, prop-types removal, and the inline-elements and constant-elements transforms ([`babel.config.js`](../../babel.config.js)).
- **Type checking** runs in parallel through `fork-ts-checker-webpack-plugin`, so a type error is reported but doesn't block a development rebuild. `npm run typecheck` (`tsc --noEmit`) checks the whole project, including `internals/templates/`. The husky pre-commit hook also runs it.
- **Tests** use `ts-jest` with the `js-with-babel` preset and Babel's `test` env, which switches to CommonJS modules and `dynamic-import-node`. See [testing.md](../testing.md).
- **ESLint** parses with `@typescript-eslint/parser` against [`tsconfig.eslint.json`](../../tsconfig.eslint.json), which adds JavaScript files and excludes `server/`, `internals/scripts/` and `internals/templates/`.

`tsconfig.json` also turns on `experimentalDecorators` and `emitDecoratorMetadata`, but no code in `app/` uses decorators.

## Strictness and known typing gaps

`tsconfig.json` sets `"strict": true` and then switches off two of the checks it includes:

| Setting | Effect |
| --- | --- |
| `"noImplicitAny": false` | Parameters and variables without types become `any` silently. For example, `Toggle` in [`app/components/Toggle/index.tsx`](../../app/components/Toggle/index.tsx) takes untyped `props`. |
| `"strictFunctionTypes": false` | Function parameter types are checked bivariantly, so some unsound callback assignments compile. |

Other gaps:

- **react-intl is effectively untyped.** [`app/types/react-intl.d.ts`](../../app/types/react-intl.d.ts) declares `IntlProvider`, `FormattedMessage`, `defineMessages`, `FormattedNumber` and `injectIntl` as `any`. Wrong props on these components, and message descriptors with mistakes, aren't caught.
- **The store types use `any`.** `InjectedStore` has `injectedReducers: any` and `injectedSagas: any`, and `InjectReducerParams` accepts `Reducer<any, any>`.
- **Errors in state are loosely typed.** `AppState.error` is `object | boolean`, and the saga stores whatever it caught.
- **`ApplicationRootState` lists a `test: any` key** that exists only for tests.

Upstream described the port this way: *"This is NOT a super strictly typed code. Type-safety logic can easily be generalized to make everything super type-safe."* If you turn on `noImplicitAny`, expect errors in the untyped components and in generator output, and check the templates in `internals/templates/` too.

## Differences from the JavaScript boilerplate

| Area | JavaScript react-boilerplate v4.0.0 | This TypeScript port (v4.1.0) |
| --- | --- | --- |
| Language | JavaScript with PropTypes | TypeScript 3.8; production builds remove prop-types |
| Reducers | Immer `produce` | Plain objects with `readonly` interfaces |
| Actions | Constants and plain creators | String `enum` constants, typesafe-actions `action()`, derived union types |
| Adding reducers and sagas | In-repo `utils/injectReducer` and `utils/injectSaga` | The [`redux-injectors`](https://github.com/react-boilerplate/redux-injectors) package (since March 2020), behind a typed wrapper |
| Compilation | Babel only | ts-loader (transpile only), then Babel, with type checking in a separate process |
| Styled-components | Direct import | Typed re-export from `styles/styled-components` |
| Tests | Jest with Babel | Jest with ts-jest (`js-with-babel` preset) |
| Generators | Produce `.js` files | Produce `.ts`/`.tsx` files, including `types.ts`, and update `ApplicationRootState` |

The JavaScript column is based on that project's v4.0.0 `package.json` and file layout. The redux-injectors change is visible in this repository's history: the TypeScript injector utilities were deleted in commit `38b48f9` ("Fixes&maintenance (#63)", 2020-03-18), and `HomePage` still contains the commented-out old imports.

## Legacy patterns and modern equivalents

These are **pointers, not instructions.** Each change affects others; read [modernization.md](../modernization.md) before starting.

| Pattern here | Modern equivalent |
| --- | --- |
| typesafe-actions, `enum` constants, hand-written reducers | Redux Toolkit `createSlice` (uses Immer internally) |
| `readonly` interfaces | RTK's development-mode immutability checks, plus `readonly` types where useful |
| redux-injectors | RTK `combineSlices().inject()` and lazy-loaded slices |
| `ThemedStyledComponentsModule` cast | styled-components `DefaultTheme` module augmentation |
| `react-intl.d.ts` stubs | Current react-intl releases, which ship their own types |
| ts-loader → Babel → webpack 4 | Vite (esbuild/Rollup) with `tsc --noEmit` for type checking |
