## Tutorials
- https://github.com/petehunt/webpack-howto
- http://andrejgajdos.com/setting-up-webpack-for-es6-react-sass-and-bootstrap/
- [Advanced Frontend Optimization (with Webpack)](http://sokra.github.io/slides/frontend-optimize)
- https://github.com/abhijeetNmishra/webpack-step-by-step
- http://www.pro-react.com/materials/appendixA/
- http://survivejs.com/webpack/

Videos
- [Using Webpack for Production JavaScript Applications](https://egghead.io/courses/using-webpack-for-production-javascript-applications)
- [Webpack Tutorial - Replace Gulp/Grunt plugins with a single tool](https://www.youtube.com/watch?v=9kJVYpOqcVU&index=13&list=WL)
- [Angular and Webpack for Modular Applications](https://egghead.io/courses/angular-and-webpack-for-modular-applications)

## Loaders
- [Using Loaders](http://webpack.github.io/docs/using-loaders.html)
- [List of Loaders](https://webpack.github.io/docs/list-of-loaders.html)
  - Style
    - https://github.com/webpack/style-loader 
    - https://github.com/webpack/css-loader
      - CSS Modules
        - https://github.com/webpack/css-loader#css-modules
        - https://github.com/css-modules/css-modules
        - https://github.com/css-modules/webpack-demo
    - https://github.com/jtangelder/sass-loader
    - https://github.com/postcss/postcss-loader
      - https://github.com/jonathantneal/precss
      - https://github.com/postcss/autoprefixer
  - https://github.com/webpack/json-loader
  - https://github.com/webpack/html-loader
  - https://github.com/webpack/source-map-loader
  - https://github.com/webpack/file-loader
  - https://github.com/webpack/extract-text-webpack-plugin
  - https://github.com/peerigon/extract-loader
  - https://github.com/shakacode/bootstrap-loader
  - https://github.com/shakacode/font-awesome-loader

## Plugins
- [Using Plugins](http://webpack.github.io/docs/using-plugins.html)
- [List of Plugins](https://webpack.github.io/docs/list-of-plugins.html)
- https://github.com/webpack/extract-text-webpack-plugin
- https://github.com/ampedandwired/html-webpack-plugin
- `webpack.HotModuleReplacementPlugin`
- `webpack.DefinePlugin`
- `webpack.LoaderOptionsPlugin`
- `webpack.optimize.UglifyJsPlugin`
- https://github.com/NekR/offline-plugin - Offline plugin (ServiceWorker, AppCache) for webpack
- https://github.com/diurnalist/chunk-manifest-webpack-plugin - Allows exporting a manifest that maps entry chunk names to their output files, instead of keeping the mapping inside the webpack bootstrap

## Development
- https://webpack.github.io/docs/webpack-dev-server.html
- https://github.com/webpack/webpack-dev-middleware
- https://github.com/glenjamin/webpack-hot-middleware

## Optimization
- http://webpack.github.io/docs/optimization.html
- [Optimizing React + ES6 + Webpack Production Build](http://moduscreate.com/optimizing-react-es6-webpack-production-build/)
- http://survivejs.com/webpack_react/building_kanban/
- [Webpack Visualizer]( https://github.com/chrisbateman/webpack-visualizer)
- [Webpack Bundle Size Analyzer](https://github.com/robertknight/webpack-bundle-size-analyzer) - A tool for finding out what contributes to the size of Webpack bundles
- https://github.com/alexkuz/webpack-chart
- https://github.com/FormidableLabs/inspectpack
- [Webpack Optimize Example](https://github.com/FrendEr/webpack-optimize-example)
- [A production-ready realtime SaaS with webpack](https://medium.com/@matt.krick/a-production-ready-realtime-saas-with-webpack-7b11ba2fa5b0#.ey3tlfhhb)

## Sample config
```js
var debug = process.env.NODE_ENV !== "production";
var webpack = require('webpack');

module.exports = {
  context: __dirname,
  devtool: debug ? "inline-sourcemap" : null,
  entry: "./js/scripts.js",
  output: {
    path: __dirname + "/js",
    filename: "scripts.min.js"
  },
  plugins: debug ? [] : [
    new webpack.optimize.DedupePlugin(),
    new webpack.optimize.OccurenceOrderPlugin(),
    new webpack.optimize.UglifyJsPlugin({ mangle: false, sourcemap: false }),
  ],
};
```

## Config helpers
- https://github.com/js-dxtools/webpack-validator
- https://github.com/henrikjoreteg/hjs-webpack

## Setup Bootstrap and Font Awesome
- Initial loaders
  - `npm install --save-dev style-loader css-loader postcss-loader sass-loader node-sass resolve-url-loader url-loader file-loader`
- Bootstrap
  - `npm install --save-dev bootstrap-loader`
  - `npm install --save bootstrap-sass`
  - add `bootstrap-loader` to `entry` section of `webpack.config.js` (before app)
- Font Awesome
  - `npm install --save-dev font-awesome-loader`
  - `npm install --save font-awesome'
  - add `font-awesome-loader` to `entry` section of `webpack.config.js` (before app)

## Webpack 2
- [What's new in webpack 2](https://gist.github.com/sokra/27b24881210b56bbaff7)
- [Webpack 2 Tree Shaking Configuration](http://moduscreate.com/webpack-2-tree-shaking-configuration/)