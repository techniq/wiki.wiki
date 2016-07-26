## Getting started
Tutorials
- [Getting Started](https://facebook.github.io/react/docs/getting-started.html)
- [I Learned How to be Productive in React in a Week and You Can, Too](https://css-tricks.com/productive-in-react/)
- Leveling Up with React
  - [React Router](https://css-tricks.com/learning-react-router/)
  - [Container Components](https://css-tricks.com/learning-react-container-components/)
  - [Redux](https://css-tricks.com/learning-react-redux/)
- Coming from Angular
  - [React for Angular Developers](http://www.sitepoint.com/react-for-angular-developers/)
  - [Coming to React from Angular](http://www.stridenyc.com/blog/coming-to-react-from-angular/)
  - [Getting to Grips with React (as an Angular developer)](https://daveceddia.com/to-react-from-angular/)
- ES6
  - [Some ES6+ features used in React development](http://www.saltycrane.com/blog/2016/03/es6-features-used-react-development/)
- [React on ES6+](https://babeljs.io/blog/2015/06/07/react-on-es6-plus)
- https://github.com/petehunt/react-howto
- [8 no-Flux strategies for React component communication](http://andrewhfarmer.com/component-communication/)
- http://buildwithreact.com/
- http://developer.telerik.com/featured/taming-react-setup/
- [Egghead cheatsheet](https://egghead.io/react-redux-cheatsheets)
- [Build your first React Redux Application](http://codepen.io/allanpope/post/build-react-redux-component)
- https://medium.com/react-ecosystem/how-to-handle-state-in-react-6f2d3cd73a0c
- https://www.ckl.io/blog/3-simple-steps-to-improve-react-redux-code/

Videos
- [Intro to Webpack, ES6, Babel, React, React-Router, Redux, and React-Redux](https://www.youtube.com/watch?v=DfRibIkjhew)
  - https://github.com/bradwestfall/react-presentation
- [React Fundamentals](https://egghead.io/series/react-fundamentals)
- https://egghead.io/lessons/react-react-fundamentals-development-environment-setup
- https://reactforbeginners.com/
- [Andrew Clark - Recomposing your React application at react-europe 2016](https://www.youtube.com/watch?v=zD_judE-bXk) - Higher-Order Components
- [Build Your First React.js App](https://egghead.io/courses/build-your-first-react-js-application?utm_content=bufferb4bda&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)

## Starter projects
- https://github.com/mxstbr/react-boilerplate
- https://github.com/gaearon/react-hot-boilerplate
- https://github.com/gaearon/react-hot-loader/blob/master/docs/README.md#starter-kits
- https://github.com/erikras/react-redux-universal-hot-example
- https://github.com/este/este
- [http://geowarin.github.io/redux-data-with-shasta.html](Consuming APIs with Redux, the Shasta way)
- https://github.com/ryanflorence/react-project
- https://github.com/coryhouse/react-slingshot
- https://github.com/codefoundries/UniversalRelayBoilerplate

## Component lifecycle
### Mounting
- `constructor(props)` (or `getDefaultProps()`, `getInitialState()`)
- `componentWillMount()`
  - Invoked once, both on the client and server, immediately before the initial rendering occurs
  - If you call setState within this method, render() will see the updated state and will be executed only once despite the state change.
- `render()`
- `componentDidMount()`
  - Invoked once, only on the client (not on the server), immediately after the initial rendering occurs
  - At this point in the lifecycle, you can access any refs to your children (e.g., to access the underlying DOM representation).
  - The `componentDidMount()` method of child components is invoked before that of parent components
  - If you want to integrate with other JavaScript frameworks, set timers using `setTimeout` or `setInterval`, or send AJAX requests, perform those operations in this method

### Updating
- `componentWillReceiveProps(nextProps)`
  - Invoked when a component is receiving new props. This method is not called for the initial render
  - Use this as an opportunity to react to a prop transition before `render()` is called by updating the state using this.setState(). The old props can be accessed via `this.props`. Calling `this.setState()` within this function will not trigger an additional render.
- `shouldComponentUpdate(nextProps, nextState)`
  - Invoked before rendering when new props or state are being received. This method is not called for the initial render or when forceUpdate is used.
  - Use this as an opportunity to return false when you're certain that the transition to the new props and state will not require a component update.
- `componentWillUpdate(nextProps, nextState)`
  - Invoked immediately before rendering when new props or state are being received. This method is not called for the initial render.
  - Use this as an opportunity to perform preparation before an update occurs.
- `render()`
- `componentDidUpdate(prevProps, prevState)`
  - Not called for the initial render
  - Use this as an opportunity to operate on the DOM when the component has been updated

### Unmounting
- `componentWillUnmount()`
  - Invoked immediately before a component is unmounted from the DOM
  - Perform any necessary cleanup in this method, such as invalidating timers or cleaning up any DOM elements that were created in `componentDidMount`

- https://facebook.github.io/react/docs/component-specs.html
- http://busypeoples.github.io/post/react-component-lifecycle/
- http://javascript.tutorialhorizon.com/2014/09/13/execution-sequence-of-a-react-components-lifecycle-methods/


## Auth
- https://loginflow.mxstbr.com/
- [Secure Your React and Redux App with JWT Authentication](https://auth0.com/blog/2016/01/04/secure-your-react-and-redux-app-with-jwt-authentication/)

## Universal / server-side rendering
- https://github.com/dimaip/server-side-rendering
- https://github.com/redfin/react-server
- https://github.com/zen-js-code/react-universal-web-apps

.NET
- https://github.com/aspnet/JavaScriptServices
- https://github.com/pauldotknopf/javascriptviewengine
  - https://github.com/pauldotknopf/react-aspnet-boilerplate

Videos
- [Reactjs - Speed up Server Side Rendering - Sasha Aickin](https://www.youtube.com/watch?v=PnpfGy7q96U&index=21&list=WL)

## Tools
- https://github.com/gaearon/react-hot-loader
- [jspm 0.17 Beta Guide](http://jspm.io/0.17-beta-guide/)
- https://github.com/facebook/react/wiki/Complementary-Tools
- https://github.com/andreypopp/autobind-decorator
- https://github.com/yannickcr/eslint-plugin-react
- [recompose](https://github.com/acdlite/recompose) - A React utility belt for function components and higher-order components

Component viewing
- [React Storybook](https://github.com/kadirahq/react-storybook)
- [Carte Blanche](https://github.com/carteb/carte-blanche)
- [Cosmos](https://github.com/skidding/cosmos)
- [ui-harness](https://github.com/philcockfield/ui-harness)

## Performance / Debugging
### Articles
- https://facebook.github.io/react/docs/perf.html
- http://benchling.engineering/performance-engineering-with-react/
- http://benchling.engineering/deep-dive-react-perf-debugging/
- [Improve React performance with Babel](https://medium.com/doctolib-engineering/improve-react-performance-with-babel-16f1becfaa25)
- [React.js pure render performance anti-pattern](https://medium.com/@esamatti/react-js-pure-render-performance-anti-pattern-fb88c101332f)
- [Tips to optimise rendering of a set of elements in React](https://medium.com/@lavrton/how-to-optimise-rendering-of-a-set-of-elements-in-react-ad01f5b161ae)
- [Component Rendering Performance in React](https://medium.com/modus-create-front-end-development/component-rendering-performance-in-react-df859b474adc)

### Libraries
- [react-addons-perf](https://facebook.github.io/react/docs/perf.html)
- [chrome-react-perf](https://github.com/crysislinux/chrome-react-perf)
- [why-did-you-update](https://github.com/garbles/why-did-you-update)
- [react-perf-component](https://github.com/sheepsteak/react-perf-component)
- [react-perf-tool](https://github.com/RamonGebben/react-perf-tool)
- babel plugins
  - [babel-plugin-transform-react-constant-elements](https://github.com/babel/babel/tree/master/packages/babel-plugin-transform-react-constant-elements)
  - [babel-plugin-transform-react-inline-elements](https://github.com/babel/babel/tree/master/packages/babel-plugin-transform-react-inline-elements)
  - [babel-plugin-transform-react-remove-prop-types](https://github.com/oliviertassinari/babel-plugin-transform-react-remove-prop-types)
  - [babel-plugin-transform-runtime](https://github.com/babel/babel/tree/master/packages/babel-plugin-transform-runtime)
  - [babel-react-optimize](https://github.com/thejameskyle/babel-react-optimize)


### Snippets
Setup `react-addons-perf` and `why-did-you-update`
```js
if (process.env.NODE_ENV !== 'production') {
  System.import('react-addons-perf').then(Perf => {
    window.ReactPerf = Perf;
  })

  // System.import('why-did-you-update').then(({whyDidYouUpdate}) => {
  //   whyDidYouUpdate(React, { include: /^SomeComponent/ })
  // });
}
```

Using `react-addons-perf`
```js
ReactPerf.start()
// Interact with page
ReactPerf.stop()
ReactPerf.printWasted()

ReactPerf.getWasted().reduce((result, item) => result += item.inclusiveRenderDuration, 0)
```

Simple implementation of `shouldComponentUpdate` using [deep-strict-equals](https://github.com/sindresorhus/deep-strict-equal)
```js
shouldComponentUpdate(nextProps, nextState) {
  return !deepStrictEqual(this.props, nextProps) || !deepStrictEqual(this.state, nextState);
}
```

Do not create new functions in `render`

**Don't**
```jsx
class MyComponent extends Component {
  render() {
    return <button onClick={e => submit()}>Submit</button>
  }
}
```

**Do**
```js
class MyComponent extends Component {
  constructor(props) {
    super(props);
    this.submit = this.submit.bind(this);
  }

  submit() {
    // ...
  }

  render() {
    return <button onClick={this.submit}>Submit</button>
  }
}
```
- See also: https://www.npmjs.com/package/autobind-decorator

Comparison
- [React Virtual DOM vs Incremental DOM vs Ember’s Glimmer: Fight](https://auth0.com/blog/2015/11/20/face-off-virtual-dom-vs-incremental-dom-vs-glimmer/)

## Animation
- https://facebook.github.io/react/docs/animation.html
- https://github.com/chenglou/react-motion
  - https://egghead.io/playlists/react-react-animation-using-react-motion
  - https://medium.com/@nashvail/a-gentle-introduction-to-react-motion-dc50dd9f2459#.q85g2xq7e
  - [SVG Toggler](http://codepen.io/monteirocode/pen/XdBrgW)
  - https://github.com/nashvail/ReactPathMenu
  - https://github.com/souporserious/react-motion-ui-pack
  - https://github.com/stoeffel/react-motion-drawer
- https://github.com/bloodyowl/react-motion-flip
- https://github.com/joshwcomeau/react-flip-move
  - https://medium.com/developers-writing/animating-the-unanimatable-1346a5aab3cd
  - https://aerotwist.com/blog/flip-your-animations/
- https://github.com/twitter-fabric/velocity-react
- https://github.com/souporserious/react-measure
- https://github.com/nkbt/react-collapse
- https://github.com/nkbt/react-height
- https://github.com/gilbox/react-imation
- https://github.com/gilbox/react-track

Related
- https://css-tricks.com/comparison-animation-technologies/

## Style
- https://facebook.github.io/react/tips/inline-styles.html
- [Modular CSS with React](https://medium.com/@pioul/modular-css-with-react-61638ae9ea3e#.cgj8lrm60)
- http://glenmaddern.com/articles/css-modules
- https://speakerdeck.com/vjeux/react-css-in-js

### Libraries
- [Comparison of CSS in JS Libraries for React](https://github.com/FormidableLabs/radium/blob/master/docs/comparison/README.md)
- [Radium](https://github.com/FormidableLabs/radium)
- https://github.com/js-next/react-style
- https://github.com/petehunt/jsxstyle
- https://github.com/Wildhoney/ReactShadow
- [color](https://github.com/Qix-/color) - https://github.com/Qix-/color

### pseudo-class cheatsheet (extract from this [video](https://www.youtube.com/watch?v=ERB1TJBn32c&feature=youtu.be&t=17m49s))

selector                | equivalent
----------------------- | ----------
`:first-child`          | `i === 0`
`:last-child`           | `i === arr.length - 1`
`:only-child`           | `i === arr.length`
`:nth-child(even)`      | `i % 2`
`:nth-child(odd)`       | `!(i % 2)`
`:nth-child(n)`         | `i === n - 1`
`:nth-last-child(n)`    | `i === arr.length - n`
`:nth-last-child(-n+3)` | `i < 3`

Video
- [Michael Chan - Inline Styles: themes, media queries, contexts, & when it's best to use CSS](https://www.youtube.com/watch?v=ERB1TJBn32c)
- [React Inline Styles and the Future of CSS](https://www.youtube.com/watch?v=k3OF4A30jSQ&list=WL&index=18)

## Components
Collection
- https://js.coach/react (old: https://react.parts)
- https://github.com/react-bootstrap/react-bootstrap
  - https://github.com/react-bootstrap/react-router-bootstrap
- http://www.material-ui.com/#/
- https://github.com/tleunen/react-mdl
- https://github.com/react-toolbox/react-toolbox
- https://www.muicss.com/docs/v1/react/introduction
- http://elemental-ui.com/
- http://www.grommet.io/docs/develop/

User interface
- https://github.com/FormidableLabs/spectacle
  - https://github.com/thejameskyle/spectacle-code-slide
- https://github.com/keyanzhang/react-atv-img
- https://github.com/bvaughn/react-virtualized - React components for efficiently rendering large lists and tabular data
- https://github.com/fatiherikli/react-designer - Easy to configure, lightweight, editable vector graphics in your react components
- http://orbjs.net/ - pivot table
- https://github.com/chenglou/react-treeview
- https://github.com/oliviertassinari/react-swipeable-views
- https://github.com/AdeleD/react-paginate
- https://github.com/reactjs/react-modal
- https://github.com/tomkp/react-split-pane
- https://github.com/philholden/subdivide

Progress bar
- https://github.com/kimmobrunfeldt/react-progressbar.js
- https://github.com/milworm/react-progress-2
- https://github.com/vn38minhtran/react-progress-bar-plus
- https://github.com/react-component/progress

React to scroll
- https://github.com/brigade/react-waypoint
- https://github.com/captivationsoftware/react-sticky
- https://github.com/yahoo/react-stickynode

Input
- https://github.com/prometheusresearch/react-forms
- https://github.com/christianalfoni/formsy-react
  - https://github.com/mbrookes/formsy-material-ui
  - https://github.com/twisty/formsy-react-components
- https://github.com/ffxsam/formous
- https://github.com/mathieudutour/react-progress-button
- https://github.com/JedWatson/react-select
- https://github.com/HubSpot/react-select-plus/
- https://github.com/furqanZafar/react-selectize
- https://github.com/chenglou/react-radio-group
- https://github.com/alexkuz/react-input-enhancements
- https://github.com/Hacker0x01/react-datepicker
- https://github.com/airbnb/rheostat - A mobile, tablet, desktop, and accessible slider for the web.

Images
- https://github.com/jossmac/react-images
- https://github.com/neptunian/react-photo-gallery
- https://github.com/xiaolin/react-image-gallery

Icons
- https://github.com/gorangajic/react-icons
- https://github.com/friktor/react-material-icons
- https://github.com/andreypopp/react-fa (Font Awesome)

Other
- https://github.com/gaearon/react-dnd
- https://github.com/nfl/react-helmet
- https://github.com/nfl/react-metrics
- https://github.com/jasonslyvia/react-lazyload
- https://github.com/mzabriskie/react-draggable
- https://github.com/clauderic/react-sortable-hoc
- https://github.com/dantrain/react-stonecutter
- https://github.com/roylee0704/react-flexbox-grid
- https://github.com/istarkov/google-map-react
- https://github.com/ctrlplusb/react-sizeme

Developer
- https://github.com/xyc/react-inspector
- https://github.com/FormidableLabs/component-playground
- https://github.com/joelburget/react-live-editor
- https://github.com/team-gryff/react-monocle
- https://github.com/lahmatiy/component-inspector

Non-DOM
- https://facebook.github.io/react-native/
- https://github.com/Izzimach/react-three
- https://github.com/Flipboard/react-canvas
- https://github.com/lavrton/react-konva (canvas)
- https://github.com/iamdustan/react-hardware

## React Router
- https://github.com/reactjs/react-router-tutorial
- [react-router](https://github.com/reactjs/react-router)
  - [react-router-redux](https://github.com/reactjs/react-router-redux)
  - [react-router-transition](https://github.com/maisano/react-router-transition)
  - [react-router-apply-middleware](https://github.com/ryanflorence/react-router-apply-middleware)
  - [use-named-routed](https://github.com/taion/use-named-routes)
  - [react-router-relative-links](https://github.com/ryanflorence/react-router-relative-links)
  - [async-props](https://github.com/ryanflorence/async-props)
  - [react-router-transition](https://github.com/maisano/react-router-transition)
  - [react-router-scroll](https://github.com/taion/react-router-scroll)
    - [scroll-behavior](https://github.com/taion/scroll-behavior)
  - [react-router-role-authorization](https://github.com/burczu/react-router-role-authorization)

## Visualizations
### d3
#### Articles
- https://github.com/joelburget/d4
- http://oli.me.uk/2015/09/09/d3-within-react-the-right-way/
- http://blog.krawaller.se/posts/using-d3-js-with-animations-in-react/
- http://swizec.com/blog/using-d3js-transitions-in-react/swizec/6797
- http://swizec.com/blog/how-to-make-a-piechart-using-react-and-d3/will/6785
- http://swizec.com/blog/animating-with-react-redux-and-d3/swizec/6775
- https://gist.github.com/chroth7/a56fafed1efc43737d11
- https://medium.com/@ilikepiecharts/playing-with-d3-version-4-react-react-motion-3d04c6eb21c9#.y6khfjam9
- http://slides.com/shirleywu/deck#/
- https://react.rocks/tag/D3
- http://formidable.com/blog/2015/05/21/react-d3-layouts/

#### Libraries
- http://formidable.com/open-source/victory/
- https://github.com/sghall/react-d3-transitions
- https://github.com/codesuki/react-d3-components
- https://github.com/uber/react-vis
- https://github.com/recharts/recharts
- https://github.com/yang-wei/rd3 (forked from https://github.com/esbullington/react-d3)
- https://github.com/react-d3-library/react-d3-library
- https://github.com/AnSavvides/d3act
- https://github.com/bgrsquared/d3-react-squared

### Other
- https://github.com/borisyankov/react-sparklines
- https://github.com/patientslikeme/react-calendar-heatmap

## Building
- Babel
  - https://github.com/loganfsmyth/babel-plugin-transform-decorators-legacy
- Webpack
  - https://medium.com/@rajaraodv/webpack-the-confusing-parts-58712f8fcad9#.m83puqt92

## Testing
- https://github.com/airbnb/enzyme
- http://facebook.github.io/jest/

## Comparison with other frameworks
- [Pros and Cons of Facebook's React vs. Web Components (Polymer)](http://programmers.stackexchange.com/questions/225400/pros-and-cons-of-facebooks-react-vs-web-components-polymer)
- [Angular 2 versus React: There Will Be Blood](https://medium.freecodecamp.com/angular-2-versus-react-there-will-be-blood-66595faafd51)

## See also
- [[React Native]]
- [[Redux]]
- [[Webpack]]
- [[Immutable Javascript]]
- [[React-vs-Angular]]

- https://github.com/mobxjs/mobx
- https://github.com/enaqx/awesome-react
- https://react.rocks
- [Style guide](https://github.com/airbnb/javascript/tree/master/react)