# Documentation

Technical documentation for **React Boilerplate TypeScript**, the TypeScript port of [react-boilerplate](https://github.com/react-boilerplate/react-boilerplate). It explains how this codebase works, how to build and test it, and how its TypeScript conventions differ from the original JavaScript boilerplate.

> [!NOTE]
> **Legacy project.** This repository's application code matches the final upstream release of the port (v4.1.0, April 2020), apart from the demo's sample username, and the upstream repository is archived. The documentation describes the code as it is, using its pinned dependency versions (React 16.13, TypeScript 3.8, Redux 4, webpack 4). Recommendations for current tooling are kept in [modernization.md](modernization.md) so they are not confused with how the code actually works.

## Contents

| Document | What it covers |
| --- | --- |
| [Architecture](architecture.md) | Startup sequence, components and containers, Redux store setup, saga execution, adding reducers and sagas at runtime, routing, API calls, build-time and runtime behavior |
| [Key notes: TypeScript decisions](general/key-notes.md) | Module resolution, typed styled-components, CSS Modules, immutability without Immer, typed Redux, the compile pipeline, strictness gaps, differences from the JavaScript boilerplate |
| [Code samples](general/code-samples.md) | Examples taken from or compatible with this codebase: typed components, actions, reducers, selectors, sagas, adding reducers and sagas, API errors, styling, i18n, tests |
| [Testing](testing.md) | Jest and React Testing Library setup, how tests are organized, test patterns for each layer, mocking, coverage, commands |
| [Build and deployment](build-and-deployment.md) | Development and production webpack pipelines, service worker, build output, Express/Apache/nginx deployment, bundle analysis |
| [Troubleshooting](troubleshooting.md) | Problems with Node.js, OpenSSL, installation, lint, Windows and the dev server, marked tested or untested |
| [Modernization](modernization.md) | Advisory upgrade roadmap: React, TypeScript, Redux Toolkit, React Router, Vite, testing, deprecated packages, security |

## Recommended reading order

1. **[Root README](../README.md)**: project overview, tech stack and installation.
2. **[Architecture](architecture.md)**: how the parts fit together at runtime.
3. **[Key notes](general/key-notes.md)**: the TypeScript conventions you need before changing code.
4. **[Code samples](general/code-samples.md)**: patterns to copy when adding a feature.
5. **[Testing](testing.md)**: how to test that feature.
6. **[Build and deployment](build-and-deployment.md)** and **[Troubleshooting](troubleshooting.md)**: when you build, ship or get stuck.
7. **[Modernization](modernization.md)**: if you plan to upgrade the stack.

## Quick start

Full instructions, including the results of a test run on Node 22, are in the root README's [Installation and Setup](../README.md#installation-and-setup) section.

```bash
npm ci                                          # install exactly what the lockfile lists
export NODE_OPTIONS=--openssl-legacy-provider   # needed for webpack 4 on Node 17+ (PowerShell: $env:NODE_OPTIONS = "--openssl-legacy-provider")
npm start                                       # dev server on http://localhost:3000
npx cross-env NODE_ENV=test jest --coverage     # tests, without the pretest lint step
npm run build                                   # production bundle in build/
```

## Architecture at a glance

- **Components** in `app/components/` only render UI. **Containers** in `app/containers/` are pages, or read and write the Redux store.
- **Redux store** ([`app/configureStore.ts`](../app/configureStore.ts)): redux-saga and connected-react-router middleware, plus a [redux-injectors](https://github.com/react-boilerplate/redux-injectors) enhancer so that pages can add their reducer and saga when they first render.
- **Routes** load lazily through `React.lazy` ([`app/utils/loadable.tsx`](../app/utils/loadable.tsx)), so each page is its own webpack chunk.
- **Types** connect every layer: action unions come from the action creators (typesafe-actions), each reducer narrows on them, and every slice is listed in `ApplicationRootState` ([`app/types/index.ts`](../app/types/index.ts)).
- **Side effects** run in sagas. The only network call is the GitHub REST API, through a `fetch` wrapper ([`app/utils/request.ts`](../app/utils/request.ts)).

The details, with diagrams, are in [architecture.md](architecture.md).

## History and attribution

- **react-boilerplate** was created by Max Stoiber. Its last JavaScript release is v4.0.0 (April 2019).
- **The TypeScript port** began in 2018. The first TypeScript implementation commit in this history, "app re-implemented with ts", is dated 2018-09-25. The port was maintained by Can Sahin and contributors until v4.1.0, when the [upstream repository](https://github.com/react-boilerplate/react-boilerplate-typescript) was archived and development moved to [react-boilerplate-cra-template](https://github.com/react-boilerplate/react-boilerplate-cra-template).
- **This repository**, [nicobaluyut1999/react-boilerplate-typescript](https://github.com/nicobaluyut1999/react-boilerplate-typescript), is owned and maintained by [Nico Baluyut](https://github.com/nicobaluyut1999), who wrote this documentation set. Changes since the upstream release cover documentation, compatibility testing, project metadata and the demo's sample username; the application's architecture and code remain the upstream authors' work. See [Ownership, Contributions and Attribution](../README.md#ownership-contributions-and-attribution).
- The port's typing approach follows [react-redux-typescript-guide](https://github.com/piotrwitek/react-redux-typescript-guide), which is worth reading alongside [key-notes.md](general/key-notes.md).
- Topics these docs don't cover (for example the general JavaScript, CSS and deployment guides) are in the [original react-boilerplate documentation](https://github.com/react-boilerplate/react-boilerplate/tree/master/docs). That documentation describes the JavaScript version, so check the [key notes](general/key-notes.md) for where the TypeScript port differs.

The project is MIT-licensed. Copyright (c) 2019 Maximilian Stoiber; see [LICENSE.md](../LICENSE.md).
