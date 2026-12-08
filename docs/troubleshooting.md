# Troubleshooting

Known problems with installing, building, linting, testing and running this 2020-era project on current systems.

Each entry is labeled:

| Label | Meaning |
| --- | --- |
| **Tested** | Reproduced, and the fix confirmed, on Node.js 22.19.0, npm 10.9.3 and Windows 11 (2026-12-07), in a clean copy installed with `npm ci` |
| **Partly tested** | The problem was reproduced, but only part of the fix was tried |
| **Not tested** | Inferred from the code, the package versions or known tool behavior; check it yourself |

## Contents

- [Which Node.js version to use](#which-nodejs-version-to-use)
- [Production build fails on Node.js 17+](#production-build-fails-on-nodejs-17)
- [Development server on Node.js 17+](#development-server-on-nodejs-17)
- [Installation warnings and lockfile changes](#installation-warnings-and-lockfile-changes)
- [Native image tools](#native-image-tools)
- [TypeScript errors](#typescript-errors)
- [ESLint crashes with "Error resolving webpackConfig"](#eslint-crashes-with-error-resolving-webpackconfig)
- [Prettier reports line-ending errors on every line (Windows)](#prettier-reports-line-ending-errors-on-every-line-windows)
- [lint:css finds no files (Windows)](#lintcss-finds-no-files-windows)
- [npm test fails before any test runs](#npm-test-fails-before-any-test-runs)
- [Commits fail in the pre-commit hook](#commits-fail-in-the-pre-commit-hook)
- [Test failures after intended changes](#test-failures-after-intended-changes)
- [Problems at runtime](#problems-at-runtime)

## Which Node.js version to use

| Node.js | Status |
| --- | --- |
| 10.13+ (`.nvmrc`: `lts/dubnium`) | The minimum in `package.json` `engines`. Not tested here; these versions have reached end of life. |
| 12–16 | Era-appropriate and use OpenSSL 1.1, so webpack 4 needs no flag. Not tested here; also end of life. |
| 17+ | Install, type check and tests work (tested on 22). The build needs `--openssl-legacy-provider` (tested), and the linters need fixes (see below). |

The rest of this page assumes a current Node.js release.

## Production build fails on Node.js 17+

**Status: Tested.**

**Symptom.** `npm run build` stops with an error from offline-plugin's loader:

```text
Error: callback(): The callback was already called.
    at context.callback (node_modules/loader-runner/lib/LoaderRunner.js:106:10)
    at node_modules/offline-plugin/lib/misc/sw-loader.js:65:12
```

**Cause.** The OpenSSL legacy flag fixes the build, which points to webpack 4's use of the MD4 hash: OpenSSL 3 (bundled with Node 17 and later) turns MD4 off by default. Here the underlying failure shows up as a secondary error from offline-plugin's loader rather than the more familiar `ERR_OSSL_EVP_UNSUPPORTED`.

**Fix (tested).** Enable OpenSSL's legacy provider for the build:

```bash
# macOS / Linux (current shell)
export NODE_OPTIONS=--openssl-legacy-provider
npm run build
```

```powershell
# Windows PowerShell (current session)
$env:NODE_OPTIONS = "--openssl-legacy-provider"
npm run build
```

The longer-term fix is to move off webpack 4 (see [modernization.md](modernization.md#build-webpack-4-to-vite)).

## Development server on Node.js 17+

**Status: Not tested.** The dev server compiles with the same webpack 4, so expect the same failure, typically `ERR_OSSL_EVP_UNSUPPORTED`, the first time it compiles. Set `NODE_OPTIONS=--openssl-legacy-provider` before `npm start` as well. The same applies to `npm run analyze`, `npm run start:production` and `start:tunnel`.

## Installation warnings and lockfile changes

**`npm ci` warnings: Tested.** `npm ci` succeeds (2,249 packages, about 6 minutes) and prints `npm warn deprecated core-js@2.6.11` several times. These are warnings only: `core-js` 2 is pulled in by older dependencies. `npm audit` reported 220 known vulnerabilities in the installed tree on 2026-12-07 (27 critical, 84 high, 100 moderate, 9 low). Most are in development and build tooling; [modernization.md](modernization.md#security-and-maintenance) covers what to do about them.

**Use `npm ci`, not `npm install`: Not tested.**

- `package-lock.json` is lockfile version 1. With npm 7 or later, `npm install` rewrites it in a newer format and may resolve different versions within the allowed ranges.
- `npm ci` installs exactly what the lockfile lists and doesn't change it.
- `npm run setup` also runs `npm install`, and first offers to replace your `.git` folder with a new repository. Only use it if you're starting a new project.
- If a later `npm install` fails with `ERESOLVE` peer dependency errors, `npm install --legacy-peer-deps` restores npm 6's behavior.

## Native image tools

**Status: Tested on Windows; not tested on Linux or macOS.**

`image-webpack-loader` relies on `mozjpeg`, `optipng-bin`, `pngquant-bin` and `gifsicle`, which download or compile native binaries during installation. On Windows with Node 22, all four installed correctly (each `vendor/` folder contained its `.exe`).

On Linux or macOS, if a binary fails to download (blocked network, unsupported CPU architecture), the package tries to build it from source and needs system build tools. The JPEG optimizer is already turned off in the webpack config (`mozjpeg: { enabled: false }`). If image optimization keeps failing, removing `image-webpack-loader` from the image rule in [`webpack.base.babel.js`](../internals/webpack/webpack.base.babel.js) avoids it; images are then copied or inlined as they are. That is a config change, outside the scope of this page.

## TypeScript errors

**A clean checkout type-checks: Tested.** `npm run typecheck` passes with no errors.

Common causes of new errors:

| Error or symptom | Cause | Fix |
| --- | --- | --- |
| `Type '"myKey"' is not assignable to type 'keyof ApplicationRootState'` when injecting | The slice isn't listed in [`app/types/index.ts`](../app/types/index.ts) | Add it at the `// [INSERT NEW REDUCER KEY ABOVE]` marker ([code sample](general/code-samples.md#6-registering-a-slice-in-the-root-state)) |
| `TS2322 … not assignable to … ReactChild` on `<ThemeProvider>` | styled-components 4 typings accept exactly one child element (tested) | Pass a single element (wrap several in a `<div>` or fragment) |
| `TS2741: Property '…' is missing` on a `Loadable` page | `loadable` keeps the page's prop types (tested) | Pass the required props through the route's `render` |
| `props.theme.…` is `any`, or theme errors | `styled` was imported from `styled-components` instead of the typed `styles/styled-components` | Change the import |
| Mistakes in react-intl usage not reported | [`app/types/react-intl.d.ts`](../app/types/react-intl.d.ts) types react-intl as `any` | Expected with these stubs; see [key-notes.md](general/key-notes.md#strictness-and-known-typing-gaps) |
| Errors appear in the terminal but the dev build still updates | `fork-ts-checker-webpack-plugin` reports type errors without blocking the bundle | Run `npm run typecheck` before committing; the pre-commit hook does too |
| `Cannot find module 'foo/bar'` for a new top-level folder | Imports resolve relative to `app/` | Put the folder under `app/`, or update the four resolver settings ([key-notes.md](general/key-notes.md#module-resolution-and-import-paths)) |

## ESLint crashes with "Error resolving webpackConfig"

**Status: Partly tested.**

**Symptom.** `npm run lint:eslint` (also run by `npm run lint`, `npm test` and lint-staged) exits with code 2 before reporting any lint results:

```text
Error resolving webpackConfig Error: Cannot find module
  '…\node_modules\react-redux\internals\webpack\webpack.prod.babel.js'
  at exports.resolve (node_modules/eslint-import-resolver-webpack/index.js:79:27)
```

**Cause.** [`.eslintrc.js`](../.eslintrc.js) gives `eslint-import-resolver-webpack` 0.12 a **relative** config path (`'./internals/webpack/webpack.prod.babel.js'`). In this environment the resolver looked for that path relative to a package inside `node_modules` (here `react-redux`) instead of the project root.

**What was tried, on a scratch copy only:**

1. **Absolute config path** (`path.resolve(__dirname, 'internals/webpack/webpack.prod.babel.js')`). It still crashed, now on `app/app.tsx` with `TypeError [ERR_INVALID_ARG_TYPE]: The "path" argument must be of type string … Received type boolean (false)`. That line is an inline-loader import (`'!file-loader?name=[name].[ext]!./images/favicon.ico'`), which the webpack resolver can't handle here.
2. **Removing the webpack resolver** and keeping `eslint-import-resolver-typescript`. ESLint then completed. Leaving aside the [line-ending errors](#prettier-reports-line-ending-errors-on-every-line-windows), it reported only three errors, all on the two inline-loader imports in `app/app.tsx`: `import/no-unresolved` (twice) and `import/extensions`.

**Fix (not applied; this needs config or code changes).** Remove the `webpack` entry under `settings['import/resolver']` in `.eslintrc.js`. Then either add `// eslint-disable-next-line import/no-unresolved, import/extensions` above the two inline-loader imports in `app.tsx`, or copy the favicon and `.htaccess` some other way. The demo code produced no other lint errors in this test.

## Prettier reports line-ending errors on every line (Windows)

**Status: Tested (problem and one workaround).**

**Symptom.** Every line of every source file fails `prettier/prettier` with `Delete ␍`.

**Cause.** With Git's `core.autocrlf=true` (the Git for Windows default), files are checked out with CRLF line endings. The repository's `.gitattributes` sets `* text=auto` (and `eol=lf` only for `*.js`), so `.ts` and `.tsx` files get CRLF too. Prettier 2.0 defaults `endOfLine` to `lf`, and the lint rule enforces that.

**Fixes:**

| Fix | Status | Notes |
| --- | --- | --- |
| Run ESLint with Prettier's `endOfLine` set to `auto` | Tested (with `--rule` on the command line) | Making it permanent means adding `"endOfLine": "auto"` to `.prettierrc` |
| Make Git check out LF endings for this repository: `git config core.autocrlf input`, then check the files out again | Not tested | Affects only your clone. Commit or stash your changes first. |
| Add `* text=auto eol=lf` to `.gitattributes` | Not tested | A repository-wide change that affects every contributor |

## lint:css finds no files (Windows)

**Status: Tested.**

**Symptom:**

```text
Error: No files matching the pattern "'./app/**/*.{js,ts,tsx}'" were found.
```

**Cause.** The `lint:css` script quotes its file pattern with **single** quotes. npm runs scripts through `cmd.exe` on Windows, which doesn't treat single quotes as quotes, so stylelint receives them as part of the pattern.

**Fix (tested).** With double quotes the pattern works and stylelint passes:

```bash
npx stylelint "./app/**/*.{js,ts,tsx}"
```

To fix the script itself, change it in `package.json` to `"lint:css": "stylelint \"./app/**/*.{js,ts,tsx}\""`.

## npm test fails before any test runs

**Status: Tested.**

`npm test` first runs `pretest`, which runs `npm run lint`. On Windows with Node 22 that fails at `lint:css` (above). On other platforms ESLint is still expected to crash (above). The tests themselves pass. To run them without the lint step:

```bash
npx cross-env NODE_ENV=test jest --coverage
```

This affects `npm run start:production` too, which starts with `npm run test`.

## Commits fail in the pre-commit hook

**Status: Not tested.** Inferred from the ESLint crash above.

husky 4 installs Git hooks when dependencies are installed in a Git working copy. The `pre-commit` hook runs `npx lint-staged && npm run typecheck`. lint-staged runs `npm run lint:eslint:fix` on staged `.ts`, `.tsx`, `.js` and `.jsx` files, so committing code is expected to fail until the ESLint crash is fixed. Committing only Markdown or JSON runs Prettier instead and isn't affected by the ESLint crash.

`git commit --no-verify` skips the hook. Use it deliberately, and run `npm run typecheck` and the tests yourself, because the hook is the only automated check in this repository.

## Test failures after intended changes

- **Snapshot mismatch after an intended UI or style change.** Review the diff, then run `npx jest -u` (or press `u` in watch mode). With `jest-styled-components`, CSS changes appear in snapshots too.
- **`Jest: "global" coverage threshold for … not met`.** New code without tests lowered the global coverage below the 98/91/98/98 thresholds in [`jest.config.js`](../jest.config.js). Add tests; for code that truly can't be tested, consider `/* istanbul ignore next */`.
- **`ReferenceError: Response is not defined`.** Jest 25's jsdom has no Fetch API. Add `import 'whatwg-fetch';` at the top of the test, as `request.test.ts` does.
- **An automatic mock has replaced a class you need.** `jest.mock('utils/request')` also mocks `ResponseError`. Don't mock the module in tests that need a real `ResponseError`.

## Problems at runtime

| Symptom | Likely cause | What to do | Status |
| --- | --- | --- | --- |
| `EADDRINUSE` on startup | Port 3000 is already in use | `PORT=4000 npm start`, or `npm start -- --port 4000` | Not tested (from [`server/port.js`](../server/port.js)) |
| 404 or blank page when reloading a deep link such as `/features` on a static host | The host has no SPA fallback | Rewrite unknown paths to `/index.html` ([deployment options](build-and-deployment.md#deployment-options)) | Not tested |
| Old version still shown after a deployment | The service worker served cached assets | Serve `sw.js` with `no-cache`; for local testing, unregister it in DevTools under Application → Service Workers | Not tested |
| "Something went wrong, please try again!" in the demo | Any failed GitHub request, including rate limiting (unauthenticated limits are low) and unknown users | Check the request in DevTools; the app doesn't show which error occurred | Not tested |
| Changes to a reducer don't hot-reload | Hot replacement doesn't apply (for example after an error) | `webpack-hot-middleware` falls back to a full reload (`reload=true`); restart the dev server if the problem persists | Not tested |
