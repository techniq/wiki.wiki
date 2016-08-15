
# Development packages (`npm install --save-dev $PKG`)
## Setup babel
- Core
  - [x] `babel-core`
  - [x] `babel-polyfill`
    - webpack entry
- Plugins/transforms (React, ES2015+)
  - [x] `babel-preset-react`
  - [x] `babel-preset-es2015-native-modules`
  - [x] `babel-plugin-transform-object-rest-spread`

### Webpack
- [x] `webpack` (^2.1.0-beta.20)
- Loaders
  - [x] `file-loader`
  - [x] `url-loader`
  - [x] `babel-loader`
  - Styles
    - [x] `style-loader`
    - [x] `css-loader`
    - [x] `postcss-loader`
      - [x] `autoprefixer`
    - [x] `sass-loader`
      - [x] `node-sass`
    - [x] `resolve-url-loader`
- Plugins
  - [x] `extract-text-webpack-plugin`
  - [x] `html-webpack-plugin`
 
### Server
  - [x] `express`
  - [x] `webpack-dev-middleware`
  - [x] `webpack-hot-middleware`
  - [x] `react-hot-loader` (^3.0.0-beta.2)

### Polyfills
- [x] `whatwg-fetch`

### ESLint
- Use airbnb's javascript rules
  - [x] `npm info eslint-config-airbnb peerDependencies | command sed 's/[\{\},]//g ; s/: /@/g' | xargs npm install --save-dev eslint-config-airbnb`
  - Create `.eslintrc` and add `{ "extends": "airbnb" }`
- [ ] `babel-eslint` (?)

### Performance
- [x] `react-addons-perf`
  - see `index.js`
- [ ] `what-did-you-update`
  - see `index.js`

### Redux
- [ ] `remote-redux-devtools` (TODO: add snippet to enable)
- [ ] `remotedev-server` (TODO: package.json scripts)

### Utilities
- [x] `rifraf`
  - Add `"clean-dist": "rimraf dist"` to `package.json` scripts

---

# Production packages (`npm install --save $PKG`)

### React
- [x] `react`
- [x] `react-dom`
- [x] `react-router` (3.0.0-alpha.2)
- [x] `react-router-scroll` (useful for scroll sync)

### Redux
- [x] `redux`
- [x] `react-redux`
- [x] `redux-thunk`
  - `redux-observable` instead?
- [x] `redux-logger` (move to development deps?)
- [ ] `normalizr` (sometimes useful)

### Bootstrap
- [x] `bootstrap-sass`
- [x] `react-bootstrap`
- [x] `react-router-bootstrap` (helper for `<Link />`

### Font awesome
- [x] `font-awesome`

### Utility
- [x] `classnames`

### Extras
- [ ] `react-flip-move`

## Files

### `server.js`
```js
const path = require('path');
const webpack = require('webpack');
const express = require('express');
const devMiddleware = require('webpack-dev-middleware');
const hotMiddleware = require('webpack-hot-middleware');
const config = require('./webpack.config')(process.env);

const app = express();
const compiler = webpack(config);

app.use(devMiddleware(compiler, {
  // publicPath: '/' + config.output.publicPath,
  historyApiFallback: true,
  stats: { colors: true },
}));

app.use(hotMiddleware(compiler));

app.use('*', (req, res, next) => {
  const filename = path.join(compiler.outputPath, 'index.html');
  compiler.outputFileSystem.readFile(filename, (err, result) => {
    if (err) {
      return next(err);
    }
    res.set('content-type', 'text/html');
    res.send(result);
    res.end();
  });
});

app.listen(3000, (err) => {
  if (err) {
    console.log(err);
  }

  console.log('Listening at http://localhost:3000/');
});

// Setup redux debugging
// const remotedev = require('remotedev-server');
// remotedev({ hostname: 'localhost', port: 3001 });
```

### `.babelrc`
```js
{
  "presets": ["es2015-native-modules", "react"],
  "plugins": ["react-hot-loader/babel", "transform-object-rest-spread"]
}
```

### `webpack.config.js`
```js
const path = require('path');
const webpack = require('webpack');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const ExtractTextPlugin = require('extract-text-webpack-plugin');
const autoprefixer = require('autoprefixer');
const dependencies = require('./package.json').dependencies;

module.exports = env => {
  const isProd = () => env.prod;
  const isDev = () => !env.prod;
  const addIf = (cond, item) => cond ? item : undefined;
  const ifProd = item => addIf(isProd(), item);
  const ifDev = item => addIf(isDev(), item);
  const removeEmpty = array => array.filter(i => !!i);
  const getDependencies = () => Object.keys(dependencies).filter(d => {
    // Ignore sass-only dependencies and react-bootstrap
    // (for smaller overall builds as app only imports some of react-bootstrap)
    return ['bootstrap-sass', 'font-awesome', 'material-colors', 'react-bootstrap'].indexOf(d) === -1
  });

  return {
    devtool: isProd() ? 'source-map' : 'cheap-module-eval-source-map',
    entry: {
      app: './src/index',
      vendor: [].concat(removeEmpty([
        'babel-polyfill',
        'whatwg-fetch',
        ifDev('react-hot-loader/patch'),
        ifDev('webpack-hot-middleware/client?reload=true'),
      ]), getDependencies()),
    },
    output: {
      filename: '[name]-[chunkhash].js',
      path: path.resolve(__dirname, 'dist'),
      // publicPath: './'
    },
    plugins: removeEmpty([
      new webpack.optimize.OccurrenceOrderPlugin(),
      new HtmlWebpackPlugin({
        template: './src/index.html',
      }),
      new ExtractTextPlugin({ filename: 'styles-[chunkhash].css', disable: isDev() }),
      new webpack.optimize.CommonsChunkPlugin({
        name: 'vendor',
        filename: isProd() ? '[name]-[chunkhash].js' : '[name].js',
      }),
      ifDev(new webpack.HotModuleReplacementPlugin()),
      ifProd(new webpack.DefinePlugin({
        'process.env': {
          NODE_ENV: '"production"',
        },
      })),
      ifProd(new webpack.LoaderOptionsPlugin({
        minimize: true,
        debug: false,
        quiet: true,
      })),
      ifProd(new webpack.optimize.UglifyJsPlugin({
        minimize: true,
        sourceMap: true,
      })),
    ]),
    resolve: {
      modules: [
        path.resolve('./src'),
        'node_modules',
      ],
    },
    module: {
      loaders: [
        {
          test: /\.js$/,
          include: path.resolve(__dirname, 'src'),
          loaders: ['babel'],
        },
        {
          test: /\.css$/,
          include: /node_modules/,
          loader: ExtractTextPlugin.extract({ fallbackLoader: 'style', loader: [
            'css?modules&importLoaders=1&localIdentName=[path][name]__[local]___[hash:base64:5]',
            'postcss',
          ] }),
        },
        {
          test: /\.css$/,
          exclude: /node_modules/,
          loader: ExtractTextPlugin.extract({ fallbackLoader: 'style', loader: [
            'css',
            'postcss',
          ] }),
        },
        {
          test: /\.scss$/,
          include: path.resolve(__dirname, 'src', 'styles'),
          loader: ExtractTextPlugin.extract({ fallbackLoader: 'style', loader: [
            'css',
            'postcss',
            'resolve-url',
            'sass?sourceMap',
          ] }),
        },
        {
          test: /\.scss$/,
          exclude: path.resolve(__dirname, 'src', 'styles'),
          loader: ExtractTextPlugin.extract({ fallbackLoader: 'style', loader: [
            'css?modules&importLoaders=1&localIdentName=[path][name]__[local]___[hash:base64:5]',
            'postcss',
            'resolve-url',
            'sass?sourceMap',
          ] }),
        },
        { test: /\.woff2?(\?v=[0-9]\.[0-9]\.[0-9])?$/, loader: 'url?limit=10000' },
        { test: /\.(ttf|eot|svg)(\?[\s\S]+)?$/, loader: 'file' },
      ],
    },
    postcss: [
      autoprefixer({ browsers: ['ie >= 9', 'last 2 versions'] }),
    ],
  }
}
```

### `src/index.js`
```js
import React from 'react';
import { render } from 'react-dom';

if (process.env.NODE_ENV !== 'production') {
  System.import('react-addons-perf').then(Perf => {
    window.ReactPerf = Perf;
  })

  // System.import('why-did-you-update').then(({whyDidYouUpdate}) => {
  //   whyDidYouUpdate(React, { include: /^SomeComponent/ })
  // });
}

import './styles/main.scss';

import configureStore from './configureStore';
export const store = configureStore();

import App from './containers/App';
const rootEl = document.getElementById('root');
render(<App store={store} />, rootEl);

if (module.hot) {
  module.hot.accept('./containers/App', () => {
    render(<App store={store} />, rootEl);
  });
}
```

### `index.html`
```html
<!doctype html>
<html>
<head>
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width" />
  <title>React Starter Project</title>
</head>

<body class="roboto">
  <div id='root'></div>
</body>

</html>
```

### `src/configureStore.js`
```js
import { createStore, applyMiddleware, compose } from 'redux';
import createLogger from 'redux-logger';
import thunk from 'redux-thunk';
import rootReducer from './reducers';

function configureStore(initialState) {
  let enhancer = null;
  if (process.env.NODE_ENV === 'production') {
    enhancer = compose(
      applyMiddleware(thunk, createLogger())
      )
  } else {
    const devTools = require('remote-redux-devtools');
    enhancer = compose(
      applyMiddleware(thunk, createLogger()),
      window.devToolsExtension ? window.devToolsExtension() : devTools({
        realtime: true,
        port: 3001
      })
    )
  }

  return createStore(rootReducer, initialState, enhancer);
}

export default configureStore;
```

### `src/containers/App.js`
```js
import React from 'react';
import { AppContainer } from 'react-hot-loader';
import { Provider } from 'react-redux';
import {
  Router,
  Route,
  IndexRoute,
  applyRouterMiddleware,
  browserHistory,
  hashHistory
} from 'react-router';
import useScroll from 'react-router-scroll';

import Layout from './Layout';
import Index from './Index';

const App = ({ store }) => (
  <AppContainer>
    <Provider store={store}>
      <Router history={browserHistory} render={applyRouterMiddleware(useScroll())}>
        <Route component={Layout}>
          <Route path="/" component={Index} />
        </Route>
      </Router>
    </Provider>
  </AppContainer>
)

export default App
```

### `src/containers/Layout.js`
```js
import React from 'react';
import { Link } from 'react-router';
import Navbar from 'react-bootstrap/lib/Navbar';
import Nav from 'react-bootstrap/lib/Nav';
import NavItem from 'react-bootstrap/lib/NavItem';
import Button from 'react-bootstrap/lib/Button';
import { LinkContainer } from 'react-router-bootstrap';

const Layout = ({ children }) => {
  return (
    <div>
      <Navbar staticTop={true}>
        <Navbar.Header>
          <Navbar.Brand>React Starter Project</Navbar.Brand>
        </Navbar.Header>
      </Navbar>

      {children}
    </div>
  )
}

export default Layout
```

# Ideas
- https://github.com/davezuko/react-redux-starter-kit
- https://github.com/wbkd/react-starterkit
- https://github.com/rauschma/react-starter-project
- https://github.com/erikras/react-redux-universal-hot-example
- https://github.com/gaearon/react-hot-boilerplate
- https://github.com/insin/nwb
- https://github.com/vesparny/react-kickstart
  - Testing with Ava, Sinon, and react-addons-test-utils
- https://github.com/mjackson/web-starter
- https://github.com/kentcdodds/es6-todomvc/blob/ae037f0341286bc8dec43be029b46d450b00cb18/webpack.config.js
  - webpack-runtime chunk, OfflinePlugin, CompressionWebpackPlugin, ProgressPlugin, webpackValidator
- https://github.com/mozilla/neo