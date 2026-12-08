# Code Samples

Patterns for writing code in this codebase, using the versions it actually pins: React 16.13, TypeScript 3.8, Redux 4, React-Redux 7.2, Redux-Saga 1.1, Reselect 4.0, typesafe-actions 5.1, redux-injectors 1.3, styled-components 4.3, react-intl 2.9, React Router 5.1, Jest 25 and React Testing Library 10.

Every sample has one of these labels:

| Label | Meaning |
| --- | --- |
| **From the app** | Copied from the file named, sometimes shortened. |
| **Verified example** | New code written for this page. It was added to a copy of the repository, type-checked with `tsc --noEmit`, linted, and its tests run (see [How the examples were verified](#how-the-examples-were-verified)). |
| **Fragment** | A partial snippet that shows where code goes. It doesn't compile on its own. |

Most verified examples belong to one small feature: a `Profile` container that loads a GitHub user and shows a loading, success or failure state. It follows the same structure as `HomePage` and the files that `npm run generate container` creates.

## Contents

1. [File layout of a container](#1-file-layout-of-a-container)
2. [Typed components and props](#2-typed-components-and-props)
3. [State and action types](#3-state-and-action-types)
4. [Action constants and action creators](#4-action-constants-and-action-creators)
5. [Reducers: loading, success and failure](#5-reducers-loading-success-and-failure)
6. [Registering a slice in the root state](#6-registering-a-slice-in-the-root-state)
7. [Memoized selectors](#7-memoized-selectors)
8. [Sagas and API error handling](#8-sagas-and-api-error-handling)
9. [Adding the reducer and saga at runtime](#9-adding-the-reducer-and-saga-at-runtime)
10. [Rendering loading, success and failure](#10-rendering-loading-success-and-failure)
11. [Lazy-loaded routes](#11-lazy-loaded-routes)
12. [Styled components and theming](#12-styled-components-and-theming)
13. [Internationalization](#13-internationalization)
14. [Testing](#14-testing)

## 1. File layout of a container

**From the app.** This is the layout of [`app/containers/HomePage/`](../../app/containers/HomePage), the same layout the container generator creates:

```text
containers/Profile/
├── constants.ts   # action type enum
├── actions.ts     # action creators
├── models.ts      # domain types (optional; keeps types.ts free of import cycles)
├── types.ts       # ContainerState and ContainerActions
├── reducer.ts     # slice reducer and initialState
├── selectors.ts   # memoized selectors
├── saga.ts        # side effects
├── messages.ts    # react-intl message descriptors
├── index.tsx      # the component
├── Loadable.tsx   # lazy-loading wrapper for routes
└── tests/         # one test file per module
```

Import modules relative to `app/` (`'components/H2'`, `'utils/request'`, `'types'`). See [Module resolution](key-notes.md#module-resolution-and-import-paths).

## 2. Typed components and props

**From the app** ([`app/components/Button/index.tsx`](../../app/components/Button/index.tsx), [`app/components/ReposList/index.tsx`](../../app/components/ReposList/index.tsx)), collected into one **verified example**:

```tsx
import React, { ReactNode, useState } from 'react';
import { ContainerState, UserData } from 'containers/App/types';

// Optional props, callback props and children (as in components/Button)
export interface ButtonProps {
  href?: string;
  onClick?(): void;
  children?: ReactNode;
}

// Deriving props from state types (as in components/ReposList)
export type ReposListProps = Pick<ContainerState, 'loading' | 'error'> &
  Pick<UserData, 'repos'>;

interface DisclosureProps {
  title: string;
  children: ReactNode;
}

export function Disclosure({ title, children }: DisclosureProps) {
  const [open, setOpen] = useState<boolean>(false);
  return (
    <div>
      <button type="button" onClick={() => setOpen(!open)}>
        {title}
      </button>
      {open && children}
    </div>
  );
}
```

Components are function components with a `Props` interface. The project doesn't use `React.FC`. `Pick`-ing from state types keeps props in step with the store when it changes. Because `noImplicitAny` is off, a component with untyped `props` (like [`Toggle`](../../app/components/Toggle/index.tsx)) still compiles. Always give props a type.

## 3. State and action types

**Verified example.** `types.ts` holds the slice's state type and the union of its actions. The union comes from the action creators, so adding a creator automatically extends it:

```ts
// containers/Profile/models.ts
// Domain types live apart from types.ts, which imports ./actions (avoids import/no-cycle)
export interface GithubUser {
  readonly login: string;
  readonly name: string | null;
  readonly public_repos: number;
}
```

```ts
// containers/Profile/types.ts
import { ActionType } from 'typesafe-actions';
import * as actions from './actions';
import { GithubUser } from './models';

/* --- STATE --- */
interface ProfileState {
  readonly loading: boolean;
  readonly error: string | null; // a serializable message, not the Error object
  readonly user: GithubUser | null;
}

/* --- ACTIONS --- */
type ProfileActions = ActionType<typeof actions>;

/* --- EXPORTS --- */
type ContainerState = ProfileState;
type ContainerActions = ProfileActions;

export { ContainerState, ContainerActions };
```

Notes:

- **Every container uses the names `ContainerState` and `ContainerActions`.** That way other files and the generator can find them, for example `import { ContainerState as HomeState } from 'containers/HomePage/types'`.
- **Domain types go in their own module.** If `actions.ts` imported a type from `types.ts`, the two files would import each other and ESLint's `import/no-cycle` rule would warn. The app does the same with `Repo` in [`containers/RepoListItem/types.ts`](../../app/containers/RepoListItem/types.ts).
- **`readonly` is shallow and only checked at compile time.** See [Immer](key-notes.md#immer).
- **Errors are stored as strings.** The demo app's `App` slice stores the caught `Error` object (`error?: object | boolean`), which is not serializable. This example stores a message string instead, which is the safer pattern.

## 4. Action constants and action creators

**Verified example.** Action types are a string `enum` with namespaced values, so two features can't accidentally share a type:

```ts
// containers/Profile/constants.ts
enum ActionTypes {
  LOAD_PROFILE = 'boilerplate/Profile/LOAD_PROFILE',
  LOAD_PROFILE_SUCCESS = 'boilerplate/Profile/LOAD_PROFILE_SUCCESS',
  LOAD_PROFILE_ERROR = 'boilerplate/Profile/LOAD_PROFILE_ERROR',
}

export default ActionTypes;
```

typesafe-actions 5's low-level `action(type, payload?)` helper keeps the literal `type` and the payload type in each creator's return type:

```ts
// containers/Profile/actions.ts
import { action } from 'typesafe-actions';

import ActionTypes from './constants';
import { GithubUser } from './models';

export const loadProfile = (username: string) =>
  action(ActionTypes.LOAD_PROFILE, username);

export const profileLoaded = (user: GithubUser) =>
  action(ActionTypes.LOAD_PROFILE_SUCCESS, user);

export const profileLoadingError = (message: string) =>
  action(ActionTypes.LOAD_PROFILE_ERROR, message);
```

The app uses `action()` everywhere, for example in [`containers/App/actions.ts`](../../app/containers/App/actions.ts). typesafe-actions 5 also offers `createAction` and `createAsyncAction`, but this codebase doesn't use them. Stick to one style.

## 5. Reducers: loading, success and failure

**Verified example.** Each `case` narrows `action.payload` to the type its creator produces. Without Immer, every case returns a new object:

```ts
// containers/Profile/reducer.ts
import ActionTypes from './constants';
import { ContainerState, ContainerActions } from './types';

export const initialState: ContainerState = {
  loading: false,
  error: null,
  user: null,
};

function profileReducer(
  state: ContainerState = initialState,
  action: ContainerActions,
): ContainerState {
  switch (action.type) {
    case ActionTypes.LOAD_PROFILE:
      return { ...state, loading: true, error: null };
    case ActionTypes.LOAD_PROFILE_SUCCESS:
      // action.payload is narrowed to GithubUser here
      return { loading: false, error: null, user: action.payload };
    case ActionTypes.LOAD_PROFILE_ERROR:
      // ...and to string here
      return { ...state, loading: false, error: action.payload };
    default:
      return state;
  }
}

export default profileReducer;
```

The app has the same three-state pattern in [`containers/App/reducer.ts`](../../app/containers/App/reducer.ts) (`LOAD_REPOS`, `LOAD_REPOS_SUCCESS`, `LOAD_REPOS_ERROR`).

> Earlier versions of this page showed `combineReducers<ContainerState, ContainerActions>` combining the *fields* of one slice. Nothing in the app does that. Slices are combined only once, in [`app/reducers.ts`](../../app/reducers.ts), shown in the next section.

## 6. Registering a slice in the root state

**Fragment.** Every slice must appear in `ApplicationRootState` ([`app/types/index.ts`](../../app/types/index.ts)). The type of injection keys is derived from it, so `useInjectReducer({ key: 'profile', … })` fails to compile until the entry exists. The container generator inserts these lines at the marker comments; add them yourself if you create a container by hand:

```ts
// app/types/index.ts
import { ContainerState as ProfileState } from 'containers/Profile/types';
// [IMPORT NEW CONTAINERSTATE ABOVE] < Needed for generating containers seamlessly

export interface ApplicationRootState {
  readonly router: RouterState;
  readonly global: AppState;
  readonly language: LanguageProviderState;
  readonly home: HomeState;
  readonly profile: ProfileState;
  // [INSERT NEW REDUCER KEY ABOVE] < Needed for generating containers seamlessly
  readonly test: any;
}
```

Reducers that must exist from startup go in [`app/reducers.ts`](../../app/reducers.ts). Feature reducers do **not** go there; they are added at runtime (section 9):

```ts
// app/reducers.ts (from the app)
export default function createReducer(injectedReducers = {}) {
  const rootReducer = combineReducers({
    global: globalReducer,
    language: languageProviderReducer,
    router: connectRouter(history),
    ...injectedReducers,
  });

  return rootReducer;
}
```

## 7. Memoized selectors

**Verified example.** A plain "slice" selector, plus selector *factories* built with `createSelector`:

```ts
// containers/Profile/selectors.ts
import { createSelector } from 'reselect';
import { ApplicationRootState } from 'types';
import { initialState } from './reducer';

// The slice is undefined until the reducer is injected, so fall back to initialState
const selectProfile = (state: ApplicationRootState) =>
  state.profile || initialState;

const makeSelectProfileUser = () =>
  createSelector(selectProfile, profile => profile.user);

const makeSelectProfileLoading = () =>
  createSelector(selectProfile, profile => profile.loading);

const makeSelectProfileError = () =>
  createSelector(selectProfile, profile => profile.error);

export {
  selectProfile,
  makeSelectProfileUser,
  makeSelectProfileLoading,
  makeSelectProfileError,
};
```

- **Fall back to `initialState`.** The type says `state.profile` always exists, but it is `undefined` until the reducer has been added. `HomePage` reads its slice *before* it calls `useInjectReducer`, so [`containers/HomePage/selectors.ts`](../../app/containers/HomePage/selectors.ts) relies on the same fallback.
- **Why factories (`makeSelect…`).** Each call returns a new memoized selector, so different component instances don't share one memoization cache.
- **Combine selectors in components with `createStructuredSelector`.** Its result goes to `useSelector` (see section 10).

## 8. Sagas and API error handling

**From the app.** The demo's worker saga reads input from the store with `select`, calls the API, and dispatches either the result or the error ([`containers/HomePage/saga.ts`](../../app/containers/HomePage/saga.ts)):

```ts
export function* getRepos() {
  const username = yield select(makeSelectUsername());
  const requestURL = `https://api.github.com/users/${username}/repos?type=all&sort=updated`;

  try {
    const repos = yield call(request, requestURL);
    yield put(reposLoaded(repos, username));
  } catch (err) {
    yield put(repoLoadingError(err));
  }
}

export default function* githubData() {
  yield takeLatest(ActionTypes.LOAD_REPOS, getRepos);
}
```

**Verified example.** This version takes its input from the action's payload, escapes it for the URL, and turns errors into messages. [`request()`](../../app/utils/request.ts) resolves with the parsed JSON (or `null` for 204/205 responses) and throws `ResponseError`, which carries the `Response`, for any non-2xx status. If the network itself fails, `fetch` rejects, usually with a `TypeError`.

```ts
// containers/Profile/saga.ts
import { call, put, takeLatest } from 'redux-saga/effects';

import request, { ResponseError } from 'utils/request';
import ActionTypes from './constants';
import { loadProfile, profileLoaded, profileLoadingError } from './actions';
import { GithubUser } from './models';

export function* getProfile(action: ReturnType<typeof loadProfile>) {
  const username = encodeURIComponent(action.payload);
  const url = `https://api.github.com/users/${username}`;

  try {
    const user: GithubUser = yield call(request, url);
    yield put(profileLoaded(user));
  } catch (err) {
    // request() throws ResponseError for non-2xx responses;
    // anything else (e.g. a TypeError from fetch) is a network failure
    const message =
      err instanceof ResponseError
        ? `GitHub responded with ${err.response.status}`
        : 'Network error';
    yield put(profileLoadingError(message));
  }
}

export default function* profileSaga() {
  yield takeLatest(ActionTypes.LOAD_PROFILE, getProfile);
}
```

- **`takeLatest` cancels a running worker when a new `LOAD_PROFILE` arrives,** so a slow response can't overwrite a newer one.
- **`yield` expressions have type `any` in TypeScript 3.8,** so annotate results yourself (`const user: GithubUser = yield call(…)`). Nothing checks that annotation against the response.
- **`ReturnType<typeof loadProfile>`** gives the worker the exact type of the action it receives.

## 9. Adding the reducer and saga at runtime

**Verified example** (from `containers/Profile/index.tsx`). Use the typed hooks in [`utils/redux-injectors`](../../app/utils/redux-injectors.tsx), not the library's own exports, so the `key` is checked against `ApplicationRootState`:

```tsx
import { SagaInjectionModes } from 'redux-injectors';
import { useInjectReducer, useInjectSaga } from 'utils/redux-injectors';

// inside the component, before reading state
useInjectReducer({ key: 'profile', reducer });
useInjectSaga({
  key: 'profile',
  saga,
  mode: SagaInjectionModes.RESTART_ON_REMOUNT, // cancel the saga on unmount
});
```

How redux-injectors 1.3 behaves:

| Behavior | Detail |
| --- | --- |
| Timing | Both hooks inject **synchronously during the first render** (guarded by a `useRef`), not in an effect |
| Reducers | Never removed. Injecting the same key again does nothing unless the reducer function itself has changed (this is what makes hot reloading work) |
| Saga mode `DAEMON` (the default) | The saga starts once and is **never cancelled**, even after the component unmounts. `HomePage` uses this mode. |
| Saga mode `RESTART_ON_REMOUNT` | The saga is cancelled on unmount and started again on the next mount |
| Saga mode `ONCE_TILL_UNMOUNT` | Like `RESTART_ON_REMOUNT`, but is not started again once it has run |

> The comment in `containers/HomePage/saga.ts` says the watcher "will be cancelled automatically on component unmount". That isn't true for `HomePage`, which uses the default `DAEMON` mode.

## 10. Rendering loading, success and failure

**Verified example.** The component adds its reducer and saga, reads three values with one structured selector, and fetches when `username` changes:

```tsx
// containers/Profile/index.tsx
import React, { useEffect } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { createStructuredSelector } from 'reselect';
import { FormattedMessage } from 'react-intl';
import { SagaInjectionModes } from 'redux-injectors';

import { useInjectReducer, useInjectSaga } from 'utils/redux-injectors';
import H2 from 'components/H2';
import LoadingIndicator from 'components/LoadingIndicator';
import { loadProfile } from './actions';
import {
  makeSelectProfileError,
  makeSelectProfileLoading,
  makeSelectProfileUser,
} from './selectors';
import reducer from './reducer';
import saga from './saga';
import messages from './messages';

interface Props {
  username: string;
}

const stateSelector = createStructuredSelector({
  user: makeSelectProfileUser(),
  loading: makeSelectProfileLoading(),
  error: makeSelectProfileError(),
});

export default function Profile({ username }: Props) {
  // Inject before reading state; both hooks run synchronously on first render
  useInjectReducer({ key: 'profile', reducer });
  useInjectSaga({
    key: 'profile',
    saga,
    mode: SagaInjectionModes.RESTART_ON_REMOUNT, // cancel the saga on unmount
  });

  const { user, loading, error } = useSelector(stateSelector);
  const dispatch = useDispatch();

  useEffect(() => {
    dispatch(loadProfile(username));
  }, [dispatch, username]);

  if (loading) {
    return <LoadingIndicator />;
  }
  if (error) {
    return <p role="alert">{error}</p>;
  }
  if (!user) {
    return null;
  }
  return (
    <section>
      <H2>{user.name || user.login}</H2>
      <FormattedMessage
        {...messages.repoCount}
        values={{ count: user.public_repos }}
      />
    </section>
  );
}
```

The app's version of the same branching is [`components/ReposList/index.tsx`](../../app/components/ReposList/index.tsx). It shows `LoadingIndicator` while loading, a generic message when `error !== false`, and the list otherwise.

## 11. Lazy-loaded routes

**Verified example.** Wrap the page with [`utils/loadable`](../../app/utils/loadable.tsx) (`React.lazy` plus `Suspense`) so that webpack puts it in its own chunk:

```tsx
// containers/Profile/Loadable.tsx
import React from 'react';
import loadable from 'utils/loadable';
import LoadingIndicator from 'components/LoadingIndicator';

export default loadable(() => import('./index'), {
  fallback: <LoadingIndicator />,
});
```

Register the route in the `<Switch>` in [`containers/App/index.tsx`](../../app/containers/App/index.tsx). With React Router 5, read URL parameters through `RouteComponentProps`:

```tsx
import React from 'react';
import { Switch, Route, RouteComponentProps } from 'react-router-dom';
import ProfilePage from 'containers/Profile/Loadable';

export default function Routes() {
  return (
    <Switch>
      <Route
        path="/users/:username"
        render={({ match }: RouteComponentProps<{ username: string }>) => (
          <ProfilePage username={match.params.username} />
        )}
      />
    </Switch>
  );
}
```

`loadable` keeps the wrapped component's prop types, so leaving out `username` on `ProfilePage` is a compile error. `Switch` and `render` are React Router 5 APIs; React Router 6 replaced them with `Routes` and `element`.

## 12. Styled components and theming

**From the app** ([`app/components/Button/StyledButton.ts`](../../app/components/Button/StyledButton.ts), [`buttonStyles.ts`](../../app/components/Button/buttonStyles.ts)): shared rules written with `css`, then used by a styled element. Always import from `styles/styled-components`:

```ts
import styled, { css } from 'styles/styled-components';

const buttonStyles = css`
  display: inline-block;
  border: 2px solid #41addd;
  color: #41addd;
`;

const StyledButton = styled.button`
  ${buttonStyles};
`;
```

**Verified example**: typed theme values, extra props, and mounting the provider:

```tsx
import React from 'react';
import styled, { css, ThemeProvider, theme } from 'styles/styled-components';

// Theme values are typed as IThemeInterface inside interpolations
export const Card = styled.section`
  background: ${props => props.theme.componentBackground};
  border: 1px solid ${props => props.theme.primary};
`;

// Extra props are declared with a type argument
interface BadgeProps {
  active: boolean;
}

export const Badge = styled.span<BadgeProps>`
  font-weight: bold;
  ${props =>
    props.active &&
    css`
      color: #41addd;
    `}
`;

// Nothing in app/ mounts a ThemeProvider yet; wrap the tree once, e.g. in app.tsx.
// In styled-components 4 typings, ThemeProvider accepts exactly one child element.
export function ThemedRoot({ children }: { children: React.ReactElement }) {
  return <ThemeProvider theme={theme.default}>{children}</ThemeProvider>;
}
```

`ThemeProvider` is typed to accept exactly one child (`React.ReactChild`). An earlier draft of this sample typed `children` as `ReactNode`, and `tsc` rejected it.

## 13. Internationalization

**Verified example.** Each module keeps its message descriptors in `messages.ts`, with IDs namespaced by a `scope`. react-intl 2.9 understands ICU message syntax, including plurals:

```ts
// containers/Profile/messages.ts
import { defineMessages } from 'react-intl';

export const scope = 'boilerplate.containers.Profile';

export default defineMessages({
  repoCount: {
    id: `${scope}.repoCount`,
    defaultMessage:
      '{count, plural, one {# public repository} other {# public repositories}}',
  },
});
```

Render the message with `<FormattedMessage {...messages.repoCount} values={{ count }} />`. Values can also be React elements, as in [`components/Footer/index.tsx`](../../app/components/Footer/index.tsx), which passes a link as `author`. Numbers use `<FormattedNumber value={…} />`, as in [`containers/RepoListItem/index.tsx`](../../app/containers/RepoListItem/index.tsx).

Translations live in [`app/translations/`](../../app/translations), one flat JSON file per locale, keyed by message ID:

```json
{
  "boilerplate.containers.Profile.repoCount": "{count, plural, one {# public repository} other {# public repositories}}"
}
```

- `npm run extract-intl` collects every descriptor from `app/**/!(*.test).ts*` into the JSON files and keeps existing translations.
- Keys missing from a non-default locale fall back to English ([`app/i18n.ts`](../../app/i18n.ts)).
- **These APIs are untyped here.** [`app/types/react-intl.d.ts`](../../app/types/react-intl.d.ts) declares react-intl's exports as `any`, so a typo in a descriptor or a prop isn't caught at compile time.

## 14. Testing

These are **verified examples**. All 10 tests passed under Jest 25. More patterns, including the app's own tests, are in [testing.md](../testing.md).

**Reducer:** call it with action creators and compare plain objects.

```ts
// containers/Profile/tests/reducer.test.ts
import profileReducer, { initialState } from '../reducer';
import { loadProfile, profileLoaded, profileLoadingError } from '../actions';

const user = { login: 'octocat', name: 'The Octocat', public_repos: 8 };

describe('profileReducer', () => {
  it('returns the initial state', () => {
    expect(profileReducer(undefined, {} as any)).toEqual(initialState);
  });

  it('sets loading on loadProfile', () => {
    expect(profileReducer(initialState, loadProfile('octocat'))).toEqual({
      ...initialState,
      loading: true,
    });
  });

  it('stores the user on profileLoaded', () => {
    const loading = { ...initialState, loading: true };
    expect(profileReducer(loading, profileLoaded(user))).toEqual({
      loading: false,
      error: null,
      user,
    });
  });

  it('stores the message on profileLoadingError', () => {
    const loading = { ...initialState, loading: true };
    expect(
      profileReducer(loading, profileLoadingError('Network error')),
    ).toEqual({ ...initialState, error: 'Network error' });
  });
});
```

**Saga:** step through the generator. Feed results in with `next(value)` and errors with `throw(error)`, and compare the effects it yields.

```ts
// containers/Profile/tests/saga.test.ts
import 'whatwg-fetch'; // provides Response in the Jest 25 jsdom environment
import { call, put, takeLatest } from 'redux-saga/effects';

import request, { ResponseError } from 'utils/request';
import ActionTypes from '../constants';
import { loadProfile, profileLoaded, profileLoadingError } from '../actions';
import profileSaga, { getProfile } from '../saga';

describe('getProfile', () => {
  it('calls the API and dispatches profileLoaded', () => {
    const gen = getProfile(loadProfile('octo cat'));
    expect(gen.next().value).toEqual(
      call(request, 'https://api.github.com/users/octo%20cat'),
    );

    const user = { login: 'octo cat', name: null, public_repos: 0 };
    expect(gen.next(user).value).toEqual(put(profileLoaded(user)));
    expect(gen.next().done).toBe(true);
  });

  it('dispatches the HTTP status for a ResponseError', () => {
    const gen = getProfile(loadProfile('missing'));
    gen.next();
    const error = new ResponseError(
      new Response('', { status: 404, statusText: 'Not Found' }),
    );
    expect(gen.throw(error).value).toEqual(
      put(profileLoadingError('GitHub responded with 404')),
    );
  });

  it('dispatches a generic message for other errors', () => {
    const gen = getProfile(loadProfile('octocat'));
    gen.next();
    expect(gen.throw(new TypeError('Failed to fetch')).value).toEqual(
      put(profileLoadingError('Network error')),
    );
  });
});

describe('profileSaga', () => {
  it('watches LOAD_PROFILE with takeLatest', () => {
    expect(profileSaga().next().value).toEqual(
      takeLatest(ActionTypes.LOAD_PROFILE, getProfile),
    );
  });
});
```

**Integration:** render the real component with the real store, mocking only the network layer. Injection, the reducer, the selectors and the saga all run for real:

```tsx
// containers/Profile/tests/index.test.tsx
import React from 'react';
import { render } from '@testing-library/react';
import { Provider } from 'react-redux';
import { IntlProvider } from 'react-intl';

import request from 'utils/request';
import configureStore from '../../../configureStore';
import history from '../../../utils/history';
import Profile from '../index';

// Replace the network layer; the reducer, selectors and saga run for real
jest.mock('utils/request');
const mockedRequest = request as jest.Mock;

const renderWithProviders = (ui: React.ReactElement) =>
  render(
    <Provider store={configureStore({}, history)}>
      <IntlProvider locale="en">{ui}</IntlProvider>
    </Provider>,
  );

describe('<Profile />', () => {
  afterEach(() => mockedRequest.mockReset());

  it('loads and renders the user', async () => {
    mockedRequest.mockResolvedValue({
      login: 'octocat',
      name: 'The Octocat',
      public_repos: 8,
    });

    const { findByText } = renderWithProviders(<Profile username="octocat" />);

    expect(await findByText('The Octocat')).toBeInTheDocument();
    expect(await findByText('8 public repositories')).toBeInTheDocument();
    expect(mockedRequest).toHaveBeenCalledWith(
      'https://api.github.com/users/octocat',
    );
  });

  it('renders the error message when the request fails', async () => {
    mockedRequest.mockRejectedValue(new TypeError('Failed to fetch'));

    const { findByRole } = renderWithProviders(<Profile username="octocat" />);

    expect(await findByRole('alert')).toHaveTextContent('Network error');
  });
});
```

`jest.mock('utils/request')` automatically mocks the whole module. `ResponseError` is mocked too, so a saga test that needs a real `ResponseError` should not mock `utils/request`.

## How the examples were verified

In December 2026, the verified examples were added to a clean copy of this repository installed with `npm ci` on Node 22.19 and npm 10.9 (Windows 11). The copy included the `Profile` container, the `profile` entry in `ApplicationRootState`, and the route, theming and props snippets as separate files. Results:

- `tsc --noEmit` reported no errors.
- ESLint reported no errors or warnings on the new files, using the project's rules with two adjustments needed on this platform: line endings ignored, and only the TypeScript import resolver (see [troubleshooting](../troubleshooting.md#eslint-crashes-with-error-resolving-webpackconfig)).
- Jest: 3 suites and 10 tests passed.

None of this code was added to the repository. The `Profile` feature exists only in these docs.
