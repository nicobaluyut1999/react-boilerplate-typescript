# Build and Deployment

How the development and production builds work, what a production build outputs, and how to serve it. All commands are npm scripts from [`package.json`](../package.json).

> [!IMPORTANT]
> The project uses webpack 4. On **Node.js 17 or later**, set `NODE_OPTIONS=--openssl-legacy-provider` before building. Without it, `npm run build` fails on Node 22 (tested). See [troubleshooting.md](troubleshooting.md#production-build-fails-on-nodejs-17).

- [Configuration files](#configuration-files)
- [Development server](#development-server)
- [Production build](#production-build)
- [Build output](#build-output)
- [Offline support and the web app manifest](#offline-support-and-the-web-app-manifest)
- [Environment variables and options](#environment-variables-and-options)
- [Deployment options](#deployment-options)
- [Bundle analysis](#bundle-analysis)
- [Continuous integration](#continuous-integration)

## Configuration files

| File | Role |
| --- | --- |
| [`internals/webpack/webpack.base.babel.js`](../internals/webpack/webpack.base.babel.js) | Shared settings: loaders, resolution, `EnvironmentPlugin`, `ForkTsCheckerWebpackPlugin`. It is a function that takes the environment-specific options. |
| [`internals/webpack/webpack.dev.babel.js`](../internals/webpack/webpack.dev.babel.js) | Development: hot reloading, error overlay, source maps |
| [`internals/webpack/webpack.prod.babel.js`](../internals/webpack/webpack.prod.babel.js) | Production: hashed file names, minification, chunk splitting, service worker, manifest, gzip |
| [`babel.config.js`](../babel.config.js) | Babel presets and plugins for each environment (see [key-notes.md](general/key-notes.md#compilation-typescript-babel-and-webpack)) |
| [`server/`](../server) | Express server used by `npm start` (development) and `npm run start:prod` |

Loaders shared by both builds:

| Files | Loaders |
| --- | --- |
| `.ts`, `.tsx` | `ts-loader` (`transpileOnly`), then `babel-loader` |
| `.js`, `.jsx` (outside `node_modules`) | `babel-loader` |
| `.css` | `style-loader` + `css-loader` (global CSS; no CSS Modules) |
| `.eot`, `.otf`, `.ttf`, `.woff`, `.woff2` | `file-loader` |
| `.svg` | `svg-url-loader`, inlined below 10 KB |
| `.jpg`, `.png`, `.gif` | `url-loader` (inlined below 10 KB) + `image-webpack-loader` (optipng, pngquant, gifsicle; mozjpeg turned off) |
| `.html` | `html-loader` |
| `.mp4`, `.webm` | `url-loader`, inlined below 10,000 bytes |

`resolve.alias` maps `react-dom` to `@hot-loader/react-dom`, the react-hot-loader build of React DOM, in **both** builds.

## Development server

`npm start` runs `node server` with `NODE_ENV=development`. [`server/middlewares/addDevMiddlewares.js`](../server/middlewares/addDevMiddlewares.js) creates a webpack compiler from the development config and attaches:

- **`webpack-dev-middleware`**, which serves the bundles from memory without writing to disk and logs errors only.
- **`webpack-hot-middleware`**, which pushes rebuilds to the browser. It works with `react-hot-loader/patch` and the `webpack-hot-middleware/client?reload=true` entry; `reload=true` falls back to a full page reload when a module can't be hot-swapped.
- **A catch-all `GET *`** that returns the in-memory `index.html`, so deep links work.

The development config also adds `ErrorOverlayPlugin`, `CircularDependencyPlugin` (warns on import cycles, doesn't fail the build), `cheap-module-source-map` source maps, and the `typescript-plugin-styled-components` transformer for readable class names. Chunk file names have no hashes (`[name].js`, `[name].chunk.js`).

`npm run start:tunnel` sets `ENABLE_TUNNEL=true` and opens a public URL with the `ngrok` package (v3.2.7). This was not tested.

## Production build

`npm run build`:

1. `prebuild` runs `npm run build:clean` (`rimraf ./build`).
2. `webpack --config internals/webpack/webpack.prod.babel.js -p` with `NODE_ENV=production`.

Main settings of the production config:

| Setting | Value | Effect |
| --- | --- | --- |
| `output.filename` / `chunkFilename` | `[name].[chunkhash].js` / `[name].[chunkhash].chunk.js` | File names change only when the content does, so files can be cached long-term |
| `optimization.runtimeChunk` | `'single'` | webpack's runtime goes in its own small `runtime.<hash>.js` |
| `optimization.splitChunks` | `chunks: 'all'`, `minSize: 0`, `maxInitialRequests: 10`, vendor group named `npm.<package>` | One chunk per npm package, so updating one dependency doesn't invalidate the others in the browser cache |
| `HashedModuleIdsPlugin` | SHA-256, 20 hex characters | Module IDs stay the same between builds |
| `TerserPlugin` | mangling on, comments removed, `ascii_only` | Minified, ASCII-only output |
| `HtmlWebpackPlugin` | `minify` with comment/whitespace/attribute removal and inline JS/CSS minification | Minified `index.html` with the chunks added |
| `CompressionPlugin` | gzip; `.js`, `.css`, `.html`; at least 10,240 bytes; `minRatio: 0.8` | Writes a `.gz` copy of larger assets only |
| `performance.assetFilter` | ignores `.map`, `main.*` and `favicon.*` | Size warnings skip those files |

No `devtool` is set, so **no source maps are emitted**, even though Terser has `sourceMap: true`. Production Babel also removes `propTypes` and applies the lodash, inline-elements and constant-elements plugins.

## Build output

A build made on 2026-12-07 (Node 22.19 with `--openssl-legacy-provider`) produced 41 files, about 1.7 MB in total:

```text
build/
├── index.html                          # minified shell with the chunks added
├── .htaccess                           # copied from app/.htaccess (via file-loader in app.tsx)
├── favicon.ico
├── runtime.<hash>.js                   # webpack runtime
├── main.<hash>.chunk.js (+ .gz)        # application entry code
├── npm.<package>.<hash>.chunk.js       # one chunk per vendor package (some with .gz)
├── <id>.<hash>.chunk.js                # lazily loaded route chunks
├── manifest.<hash>.json                # web app manifest
├── icon_<size>x<size>.<hash>.png       # manifest and iOS icons (72–512 px)
├── <hash>.jpg                          # header banner (larger than the 10 KB inline limit)
├── sw.js (+ .gz)                       # service worker generated by offline-plugin
└── main.<hash>.chunk.js.LICENSE.txt    # license comments extracted by Terser
```

Exact file names change with content and dependencies. Only 6 of the 18 JavaScript files got a `.gz` copy, because of the size and compression-ratio thresholds.

## Offline support and the web app manifest

**Service worker.** [`offline-plugin`](https://github.com/NekR/offline-plugin) 5.0.7 generates `sw.js`, and `app.tsx` registers it only when `NODE_ENV === 'production'`:

| Option | Value | Meaning |
| --- | --- | --- |
| `responseStrategy` | `'network-first'` | Try the network first and use the cache when offline |
| `appShell` | `'/'` | Navigation requests fall back to the cached `/` (the SPA shell) |
| `caches.main` | `[':rest:']` | Every asset not listed elsewhere is cached when the service worker installs |
| `caches.additional` | `['*.chunk.js']` | Chunks are cached after the main group, and failures here don't stop installation |
| `excludes` | `['.htaccess']` | Not cached |
| `AppCache` | not set (offline-plugin 5's default is `false`) | No AppCache manifest is generated, and the build contains no `appcache/` folder. The comment in `app.tsx` that mentions "ServiceWorker and AppCache" is out of date. |

**Web app manifest.** `webpack-pwa-manifest` writes `manifest.<hash>.json`, generates icons from [`app/images/icon-512x512.png`](../app/images/icon-512x512.png), and adds the `<link>` tags. The name, short name, colors and description are still the boilerplate's placeholders (`React Boilerplate`, `React BP`, `My React Boilerplate-based project!`) and should be changed for a real project.

**Caching.** After a deployment, browsers that already have the old service worker keep it until a new `sw.js` is fetched and installed. Serve `sw.js` with `no-cache` headers; the Apache and nginx samples below do this.

## Environment variables and options

| Name | Read by | Effect |
| --- | --- | --- |
| `NODE_ENV` | npm scripts (through `cross-env`), webpack `EnvironmentPlugin` (default `development`), Babel env, Express | Chooses the development or production middleware, Babel plugins, and code paths compiled into the app |
| `PORT` / `--port` | [`server/port.js`](../server/port.js) | Server port (default `3000`) |
| `HOST` / `--host` | [`server/index.js`](../server/index.js) | Address to bind; if unset, Node's default (all interfaces) is used and the log prints `localhost` |
| `ENABLE_TUNNEL` / `--tunnel` | `server/index.js` | Opens an ngrok tunnel. `ENABLE_TUNNEL` only works in development; `--tunnel` works in any mode. |
| `NODE_OPTIONS=--openssl-legacy-provider` | Node.js | Needed for webpack 4 on Node 17+ |

Pass server options to an npm script after `--`, for example `npm run start:prod -- --port 8080`. The server parses arguments with `minimist`.

`EnvironmentPlugin` exposes **only** `NODE_ENV` to the browser bundle. To use other build-time variables in client code, add them to that plugin in `webpack.base.babel.js`.

## Deployment options

All options serve the contents of `build/` and must return `index.html` for unknown paths, because routing happens in the browser.

### Express (`npm run start:prod`)

[`server/middlewares/addProdMiddlewares.js`](../server/middlewares/addProdMiddlewares.js) uses `compression()` (gzip on the fly), `express.static('build')`, and a catch-all that sends `index.html`.

- **`start:prod` doesn't build.** Run `npm run build` first. `npm run start:production` runs tests, build and server in one go, but its test step currently fails at the lint stage on Windows (see [troubleshooting](troubleshooting.md#npm-test-fails-before-any-test-runs)).
- **Possible bug: the `.gz` rewrite never runs.** `server/index.js` defines `app.get('*.js', …)`, which rewrites requests to the pre-built `.gz` files. It is registered *after* the static middleware and the catch-all, so as far as the code shows it never runs, and JavaScript is compressed on the fly instead. If it did run, it would break the 12 JavaScript files that have no `.gz` copy. This comes from reading the code; it wasn't observed on a running server.
- **No security headers.** The server adds no caching or security headers. Put it behind a reverse proxy or add the headers yourself for production.

### Apache: `.htaccess`

[`app/.htaccess`](../app/.htaccess) is copied into `build/`. It:

- **Redirects HTTP to HTTPS** (`RewriteRule … [R,L]`, a temporary 302 redirect).
- **Sends any path that isn't a file or folder to `/`,** so the SPA handles it.
- **Serves `sw.js` with `no-cache`/`no-store` headers** when `mod_headers` is enabled.

It needs `mod_rewrite`, and `AllowOverride` must allow `.htaccess` files.

### nginx: `app/.nginx.conf`

[`app/.nginx.conf`](../app/.nginx.conf) is a **sample**. It is not copied into `build/`, and it has placeholders to replace: `server_name example.com`, the certificate and key paths, and `root /var/www/`. It:

- **Redirects port 80 to HTTPS.**
- **Allows only TLS 1.2,** with a fixed cipher list and an HSTS header (`max-age=15768000`).
- **Uses `try_files $uri /index.html` for the SPA fallback.**
- **Serves `sw.js` with `no-cache`.**

The TLS settings date from 2020. Check them against current guidance (for example, TLS 1.3 support) before using them.

### Static hosting and CDNs

This hasn't been tested with any particular host. In general:

- Configure a fallback that rewrites unknown paths to `/index.html`.
- Serve `sw.js` and `index.html` with `no-cache`.
- Hashed assets (`*.<hash>.js`, icons, `manifest.<hash>.json`) can be cached long-term with `immutable`.

## Bundle analysis

`npm run analyze` deletes any old `stats.json`, runs the production webpack config with `--json > stats.json`, and then suggests uploading the file to [webpack.github.io/analyse](http://webpack.github.io/analyse/). It runs the production build, so on Node 17+ it needs `NODE_OPTIONS=--openssl-legacy-provider` too (not tested).

## Continuous integration

[`.travis.yml`](../.travis.yml) and [`appveyor.yml`](../appveyor.yml) come from the upstream project. The Travis config ran `node ./internals/scripts/generate-templates-for-linting`, then `npm test -- --maxWorkers=4` and `npm run build`, and uploaded coverage to Coveralls. Both were tied to upstream's CI accounts, travis-ci.org has shut down, and neither runs for this repository. A new CI setup would also need the fixes in [troubleshooting.md](troubleshooting.md) before `npm test` can pass on current Node versions.
