
## Development packages (`npm install --save-dev $PKG`)
## Setup babel
- Core
  - `babel-core`
  - `babel-polyfill`
    - webpack entry
- Plugins/transforms (React, ES2015+)
  - `babel-preset-react`
  - `babel-preset-es2015-native-modules`
  - `babel-plugin-transform-object-rest-spread`

### Webpack
- `webpack` (^2.1.0-beta.13)
- Loaders
  - `file-loader`
  - `url-loader`
  - `babel-loader`
  - Styles
    - `style-loader`
    - `css-loader`
    - `postcss-loader`
      - `autoprefixer`
    - `sass-loader`
      - `node-sass` (require explicitly?)
      - `resolve-url-loader` (no longer used? - https://github.com/bholloway/resolve-url-loader)
- Plugins
  - `extract-text-webpack-plugin`
  - `html-webpack-plugin`
 
### Server
  - `express` (@4)
  - `webpack-dev-middleware`
  - `webpack-hot-middleware`
  - `react-hot-loader` (^3.0.0-beta.1)

### Polyfills
- `whatwg-fetch`

### ESLint
- Use airbnb's javascript rules
  - `npm info eslint-config-airbnb peerDependencies | command sed 's/[\{\},]//g ; s/: /@/g' | xargs npm install --save-dev "$PKG"`
  - Create `.eslintrc` and add `{ "extends": "airbnb" }`
- `babel-eslint` (?)

### Performance
- `react-addons-perf`
- `what-did-you-update`

### Redux
- `remote-redux-devtools` (TODO: add snippet to enable)
- `remotedev-server` (TODO: package.json scripts)

### Utilities
- `rifraf`
  - Add `"clean-dist": "rimraf dist"` to `package.json` scripts

---

## Production packages (`npm install --save $PKG`)

### React
- `react`
- `react-dom`
- `react-router` (3.0.0-alpha.2)
- `react-router-scroll` (useful for scroll sync)

### Redux
- `redux`
- `react-redux`
- `redux-thunk`
  - `redux-observable` instead?
- `redux-logger` (move to development deps?)
- `normalizr` (sometimes useful)

### Bootstrap
- `bootstrap-sass`
- `react-bootstrap`
- `react-router-bootstrap` (helper for `<Link />`

### Font awesome
- `font-awesome`

### Utility
- `classnames`

### Extras
- `react-flip-move`