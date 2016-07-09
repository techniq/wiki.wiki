- ES6 / es2015
  - babel
  - node support (node.green)
  - Features (arrow functions, class, template strings, destructing, rest/spread, ...)
    - https://ponyfoo.com/articles/es6
    - [Template literals / string](https://ponyfoo.com/articles/all-aboard-the-es6-javascript-train#template-literals)
      - Variables
      - Multiline
      - [common-tags](https://github.com/declandewet/common-tags)
    - `let`/`const`
    - [Destructuring](https://ponyfoo.com/articles/es6-destructuring-in-depth)
      - Use Cases for Destructuring (parameters, React, import statement, etc)
    - Symbols
    - Iterators
    - Generators
    - Promises
      - `Promise.all(...promises)`, `Promise.resolve(value)`, `Promise.reject(reason)`
    - Maps / WeekMaps
    - Sets / WeakSets
    - Proxy
    - Array
      - Array.from / Array.of
      - Array.find
      - [Array.prototype.includes](https://ponyfoo.com/articles/es2016-features-and-ecmascript-as-a-living-standard#arrayprototypeincludes)
    - Object
      - Object.assign()
      - ...other Object functions
    - [Modules](https://ponyfoo.com/articles/es6#modules)
- React
  - [Why](https://facebook.github.io/react/docs/why-react.html)
    - Fast
    - Small - 44k react + 456B react-dom (gzipped)
      - Angular 1.x - 55k
    - Simple
      - "render" (ES6 class / function only)
    - Hot reloading
      - Separation of state
    - Universal / Server side rendering (sometimes called isomorphic)
    - Simplier than Angular 2.x (personal preference), concepts and syntax (mostly *just javascript)
    - Renders / other
      - ReactDOM 
      - React Native
      - react-canvas (Flipboard)
      - react-three
      - react-hardware
  - Comparison to Angular 1.x (and maybe 2)
    - No `angular.module()`, ES6 imports
  - state / props (setState, lifecycle methods)
    - PropTypes
  - VirtualDOM / diffing
  - JSX
    - JSX is compiled to Javascript (`React.createElement('tagName', props, children)`)
      - Not a string (and not HTML)
      - Example

```js
// This is valid JSX:
<div>
  <span className='greeting'>
    <strong>Hello</strong>
    <strong>World</strong>
  </span>
</div>
```

```js
// ...which compiles to this call:
React.createElement('div', null,
  React.createElement('span', {className: 'greeting'},
      React.createElement('strong', null, 'Hello'),
      React.createElement('strong', null, 'World')
    ));
Technically, these React.createElement calls don’t make real DOM nodes, they create virtual DOM nodes.
```
- https://daveceddia.com/to-react-from-angular/

      - Compare to Angular 1.x example
        - Angular 1.x - `<song-name song="ctrl.song"></song-name>`
          - `song-name` but named `songName`
        - React - `<SongName song={theSong} />`
    - children (this.props.children)
    - objects as props
    - functions as props
    - "DOM" as variables
    - Just javascript (map for ng-repeat, terinary/&& for `ng-if`, etc)
    - Gotchas
      - `className` (properties not attribute)
      - style attributes uses camelCase (`marginTop` not `margin-top`)
        - [Shorthand](https://facebook.github.io/react/tips/style-props-value-px.html) for pixel values (no `px` suffix)
        - Shorthand properties (background, font, margin, border, etc) may not work (at least for react native) and should use explicit versions (background-color, border-width, etc)
      - https://facebook.github.io/react/docs/dom-differences.html
  - Component lifecycle
    - Similar to web components
  - ES6 - http://www.saltycrane.com/blog/2016/03/es6-features-used-react-development/
  - Explain concepts
    - key
  - Libraries
    - react-router
    - react-motion
    - react-bootstrap
    - material-ui
    - react-forms
    - react-dnd
    - spectacle
    - react-*
    - Radium / CSS Modules
    - Victory
  - React native
    - [View](https://facebook.github.io/react-native/docs/view.html)
    - Flexbox
    - APIs (geolocation, fetch, ...)
  - Tools
    - React hot loader
    - React Storyboard
    - Carte Blanche
  - Docs
    - https://facebook.github.io/react/docs/getting-started.html
    - https://github.com/techniq/wiki/wiki/React
    - https://github.com/techniq/wiki/wiki/React-Native
- Webpack
  - css-loader (CSS Modules)
  - tree-shaking (v2)
  - Visualizations
- Redux / MobX
  - reselect
- Immutable.js
- Flexbox
- CSS Modules
- postCSS
  - autoprefixer
  - precss
- RxJS / Observables
- d3
- Service Worker
- JWT
- OData