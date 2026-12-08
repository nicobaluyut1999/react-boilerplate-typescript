# Testing

How the test suite is set up and organized, and how to write tests for each layer of the app. Examples are taken from the repository. Runnable tests for a new feature are in [code-samples.md](general/code-samples.md#14-testing).

- [Tools](#tools)
- [Configuration](#configuration)
- [How tests are organized](#how-tests-are-organized)
- [Patterns by layer](#patterns-by-layer)
- [Mocking](#mocking)
- [Coverage](#coverage)
- [Commands](#commands)
- [Last recorded run](#last-recorded-run)
- [Gaps and caveats](#gaps-and-caveats)

## Tools

| Tool | Version | Role |
| --- | --- | --- |
| Jest | 25.1 | Test runner, assertions, mocks, coverage (jsdom environment, Jest 25's default) |
| ts-jest | 25.2 | Compiles `.ts`/`.tsx` test and source files using `tsconfig.json` |
| @testing-library/react | 10.0 | Renders components and queries the DOM the way a user would |
| @testing-library/jest-dom | 5.1 | DOM matchers such as `toBeInTheDocument` and `toHaveAttribute` |
| jest-styled-components | 6.3 | Puts the generated CSS into snapshots and stabilizes class names |
| react-test-renderer | 16.13 | Used by two snapshot tests: `Footer` (full render) and `App` (shallow render with `react-test-renderer/shallow`) |
| whatwg-fetch | 3.0 | Provides `Response` for tests of the request utility and sagas |

There is no end-to-end or browser test tool, and no request-mocking library such as MSW or nock.

## Configuration

[`jest.config.js`](../jest.config.js):

| Setting | Value | Why |
| --- | --- | --- |
| `preset` | `ts-jest/presets/js-with-babel` | ts-jest compiles TypeScript; babel-jest compiles JavaScript |
| `transform` | `^.+\.(ts(x?)\|js)$` → `ts-jest` | Every source file goes through ts-jest |
| `testRegex` | `tests/.*\.test\.(js\|ts(x?))$` | Only files inside a `tests/` folder count as tests |
| `moduleDirectories` | `['node_modules', 'app']` | Lets tests import `'containers/…'` the same way webpack does |
| `moduleNameMapper` | stylesheets → [`internals/mocks/cssModule.js`](../internals/mocks/cssModule.js); images, fonts and media → [`internals/mocks/image.js`](../internals/mocks/image.js) | Turns asset imports into constant strings (`'CSS_MODULE'`, `'IMAGE_MOCK'`) |
| `setupFilesAfterEnv` | [`internals/testing/test-bundler.js`](../internals/testing/test-bundler.js), `@testing-library/jest-dom/extend-expect` | Loads the same polyfills as the app, plus the DOM matchers |
| `collectCoverageFrom` | `app/**/*.{js,jsx,ts,tsx}` minus tests, `app.tsx`, `global-styles.ts`, `Loadable` files and generator output (`RbGenerated*`) | Measures coverage of the application code only |
| `coverageThreshold` | statements 98, branches 91, functions 98, lines 98 | The run fails if coverage drops below these |
| `watchPlugins` | `jest-watch-typeahead` | Filter by file name or test name in watch mode |

Babel's `test` env ([`babel.config.js`](../babel.config.js)) switches to CommonJS modules and adds `dynamic-import-node`, so `import()` (used by `loadable` and the `Loadable.tsx` files) works in Node. [`app/types/jest-dom.d.ts`](../app/types/jest-dom.d.ts) makes the jest-dom matcher types visible to `tsc`.

## How tests are organized

Tests live in a `tests/` folder next to the module they test, one test file per source file:

```text
containers/HomePage/
├── reducer.ts
├── saga.ts
└── tests/
    ├── reducer.test.ts
    ├── saga.test.ts
    ├── index.test.tsx
    └── __snapshots__/
```

Inventory (70 suites):

| Location | Files | What they cover |
| --- | --- | --- |
| `app/components/` | 28 | Rendering of presentational components and their styled parts |
| `app/containers/` | 30 | Page rendering and behavior, reducers, selectors, action creators, the saga |
| `app/utils/` | 2 | `request` and `loadable` |
| `app/tests/` | 2 | `configureStore` and `i18n` |
| `internals/templates/` | 8 | The minimal app that `npm run clean` installs (counted by `testRegex`, but outside `collectCoverageFrom`) |

Of the 62 app test files, 22 test a module's `index`, 26 test small styled parts (`Wrapper`, `A`, `Img`, `Ul`, and so on), and the rest test reducers (3), selectors (3), actions (3), the saga, `request`, `loadable`, the store and i18n. 18 snapshot files belong to the app and 4 to the templates.

## Patterns by layer

### Presentational components

Render with React Testing Library, find elements by text or role, simulate events with `fireEvent`, and assert with jest-dom ([`components/Button/tests/index.test.tsx`](../app/components/Button/tests/index.test.tsx)):

```tsx
const renderComponent = (props: Props & { type?: any } = {}) => {
  const utils = render(
    <Button href={href} {...props}>
      {children}
    </Button>,
  );
  const button = utils.queryByText('Test')!.parentNode! as HTMLElement;
  return { ...utils, button };
};

it('should handle click events', () => {
  const onClickSpy = jest.fn();
  const { button } = renderComponent({ onClick: onClickSpy });
  fireEvent.click(button);
  expect(onClickSpy).toHaveBeenCalled();
});
```

### Styled-components

Importing `jest-styled-components` makes snapshots include the generated CSS rules and replace hashed class names with `c0`, `c1`, …, so a style change shows up in the snapshot diff ([`components/Header/tests/A.test.tsx`](../app/components/Header/tests/A.test.tsx)). The same files also check that valid HTML attributes are passed through and invalid ones are dropped:

```text
exports[`<A /> should match the snapshot 1`] = `
.c0 {
  color: #41addd;
  padding: 2em 0;
}
...
```

### Containers with the real store

Container tests build a real store with `configureStore({}, history)` and wrap the component in the providers it needs. Here the action creator is mocked, so the test can spy on it and no network request is made ([`containers/HomePage/tests/index.test.tsx`](../app/containers/HomePage/tests/index.test.tsx)):

```tsx
jest.mock('containers/App/actions');

const renderHomePage = store =>
  render(
    <Provider store={store}>
      <IntlProvider locale="en">
        <HelmetProvider>
          <HomePage />
        </HelmetProvider>
      </IntlProvider>
    </Provider>,
  );

it('should fetch repos if the form is submitted when the username isn`t empty', () => {
  const { container } = renderHomePage(store);
  store.dispatch(changeUsername('julienben'));
  fireEvent.submit(container.querySelector('form')!);
  expect(appActions.loadRepos).toHaveBeenCalled();
});
```

This makes the test a small integration test: the reducers and the injection hooks run for real, while the dispatched `loadRepos` is replaced.

### Reducers

Call the reducer directly with an action creator's result and compare plain objects. An `undefined` state with an empty action checks the initial state ([`containers/HomePage/tests/reducer.test.ts`](../app/containers/HomePage/tests/reducer.test.ts)):

```ts
expect(homeReducer(undefined, {} as any)).toEqual({ username: '' });
expect(homeReducer(state, changeUsername('mxstbr'))).toEqual({ username: 'mxstbr' });
```

### Selectors

Give a selector a partial state object. The tests cast it, either `as ApplicationRootState` or as `any`, because a full root state isn't needed ([`containers/App/tests/selectors.test.ts`](../app/containers/App/tests/selectors.test.ts)):

```ts
const mockedState = { global: { currentUser: 'mxstbr' } } as ApplicationRootState;
expect(makeSelectCurrentUser()(mockedState)).toEqual('mxstbr');
```

### Sagas

Step through the generator by hand. `next(value)` passes in the result of the previous effect and `throw(error)` simulates a failed call. The tests check each yielded effect, sometimes as a snapshot ([`containers/HomePage/tests/saga.test.ts`](../app/containers/HomePage/tests/saga.test.ts)):

```ts
getReposGenerator = getRepos();
expect(getReposGenerator.next().value).toMatchSnapshot();          // select(...)
expect(getReposGenerator.next(username).value).toMatchSnapshot();  // call(request, url)

const putDescriptor = getReposGenerator.next(response).value;
expect(putDescriptor).toEqual(put(reposLoaded(response, username)));

// error path (in a separate test, after the same two steps)
const error = new Error('Some error');
expect(getReposGenerator.throw(error).value).toEqual(put(repoLoadingError(error)));
```

This needs no mocks or network access, but it depends on the exact order of effects: reorder two `yield`s and the test fails even if the behavior is the same. The watcher is tested by comparing its first effect with `takeLatest(ActionTypes.LOAD_REPOS, getRepos)`.

### Utilities

- **`request`.** The test replaces `window.fetch` with `jest.fn()` returning `whatwg-fetch` `Response` objects for 200, 204 and 404 ([`utils/tests/request.test.ts`](../app/utils/tests/request.test.ts)).
- **`loadable`.** It renders the wrapped component with and without a fallback and takes snapshots ([`utils/tests/loadable.test.tsx`](../app/utils/tests/loadable.test.tsx)).
- **`configureStore`.** It checks the store's API, and mocks `redux-devtools-extension` to confirm DevTools are used outside production ([`app/tests/store.test.ts`](../app/tests/store.test.ts)).

## Mocking

| Technique | Where it's used | Example |
| --- | --- | --- |
| Automatic module mock, then `mockImplementation` | Action creators | `jest.mock('containers/App/actions')`, then `loadRepos.mockImplementation(() => ({ type: '' }))` |
| Module mock with a factory | Third-party modules, JSON data | `jest.mock('redux-devtools-extension', () => ({ composeWithDevTools: jest.fn() }))`; `jest.mock('../translations/en.json', () => ({ … }))` in `app/tests/i18n.test.ts` |
| Replacing a global | Network | `window.fetch = jest.fn()` in `request.test.ts` |
| `moduleNameMapper` | Stylesheets and binary assets | Every `.css` import becomes `'CSS_MODULE'`; every image becomes `'IMAGE_MOCK'` |
| Mocking the network layer for an integration test | Saga + store + component | `jest.mock('utils/request')` (see [code-samples.md](general/code-samples.md#14-testing)) |

`jest.mock` calls are hoisted above imports, so the mocked module is in place before the code under test loads.

## Coverage

`npm test` runs Jest with `--coverage`. Reports go to `coverage/` (terminal summary, HTML in `coverage/lcov-report/`, and `coverage/lcov.info` for `npm run coveralls`). The thresholds in `jest.config.js` (98% statements, 91% branches, 98% functions, 98% lines) are enforced **globally**, not per file.

Files left out of coverage on purpose: `app/app.tsx` (startup code that doesn't run under Jest), `app/global-styles.ts`, and the `Loadable.tsx` wrappers. `configureStore.ts` marks the DevTools branch and the hot-reload block with `/* istanbul ignore next */`.

## Commands

| Command | What it runs |
| --- | --- |
| `npm test` | `pretest` (deletes `coverage/`, then runs `npm run lint`: typecheck, stylelint, ESLint), then `jest --coverage` |
| `npm run test:watch` | `jest --watchAll` |
| `npx cross-env NODE_ENV=test jest --coverage` | The test suite without the lint step |
| `npx jest app/containers/HomePage` | Only the tests whose path matches |
| `npx jest -t "should render"` | Only tests whose name matches |
| `npx jest -u` | Rewrites snapshots after an intended change. Review the diff before committing. |

> [!WARNING]
> On Node 22 under Windows, `npm test` stops at the `pretest` lint step because ESLint crashes and the `lint:css` pattern matches no files. See [troubleshooting.md](troubleshooting.md#npm-test-fails-before-any-test-runs). Run Jest directly instead, as shown above.

## Last recorded run

On 2026-12-07, with Node 22.19.0 and npm 10.9.3 on Windows 11, `npx cross-env NODE_ENV=test jest --coverage` on a clean `npm ci` install gave:

| Metric | Result | Threshold |
| --- | --- | --- |
| Test suites | 70 passed / 70 | — |
| Tests | 212 passed / 212 | — |
| Snapshots | 32 passed / 32 | — |
| Statements | 99.61% | 98% |
| Branches | 95.65% | 91% |
| Functions | 98.63% | 98% |
| Lines | 99.6% | 98% |

The run took about 84 seconds. These numbers describe that one run. Run the suite again after any change; don't rely on them.

## Gaps and caveats

- **No end-to-end tests.** Routing between pages, lazy chunk loading in a real browser, the service worker, and the real GitHub API are not tested.
- **No tests for the server and tooling.** `server/`, `internals/scripts/` and the webpack configs have none. The original CI generated sample components and containers and linted them (`internals/scripts/generate-templates-for-linting.js`), but that ran only in the upstream CI.
- **Saga tests check each step.** They are precise but break easily when effects are reordered. Tools such as `redux-saga-test-plan`, which run the saga and check the final result (not installed here), avoid this.
- **Many snapshot tests.** Large snapshots are easy to approve with `-u` without reading them. Prefer explicit assertions for behavior.
- **Type-casting mocked state.** Selector tests cast partial state with `as any`, so a mocked state can drift from the real `ApplicationRootState` without a compile error.
- **Old test APIs.** Some tests use `done` callbacks (`request.test.ts`) and the RTL 10 `cleanup` call. Newer versions of the test libraries change some of these APIs; see [modernization.md](modernization.md#testing).
