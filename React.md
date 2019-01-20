## Getting started
Tutorials
- https://github.com/ericdouglas/react-roadmap
- [Getting Started](https://facebook.github.io/react/docs/getting-started.html)
- [I Learned How to be Productive in React in a Week and You Can, Too](https://css-tricks.com/productive-in-react/)
- Leveling Up with React
  - [React Router](https://css-tricks.com/learning-react-router/)
  - [Container Components](https://css-tricks.com/learning-react-container-components/)
  - [Redux](https://css-tricks.com/learning-react-redux/)
- ES6
  - [Some ES6+ features used in React development](http://www.saltycrane.com/blog/2016/03/es6-features-used-react-development/)
  - [React on ES6+](https://babeljs.io/blog/2015/06/07/react-on-es6-plus)
- JSX
  - [JSX (react) in depth - an interactive tutorial](http://blog.klipse.tech/javascript/2016/12/14/jsx.html?utm_content=bufferee8c4&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)
- https://github.com/petehunt/react-howto
- [8 no-Flux strategies for React component communication](http://andrewhfarmer.com/component-communication/)
- http://buildwithreact.com/
- http://developer.telerik.com/featured/taming-react-setup/
- [Egghead cheatsheet](https://egghead.io/react-redux-cheatsheets)
- [Build your first React Redux Application](http://codepen.io/allanpope/post/build-react-redux-component)
- https://medium.com/react-ecosystem/how-to-handle-state-in-react-6f2d3cd73a0c
- https://www.ckl.io/blog/3-simple-steps-to-improve-react-redux-code/
- [React Workshop](https://github.com/jesstelford/react-workshop)
- [React Binding Patterns: 5 Approaches for Handling `this`](https://medium.com/@housecor/react-binding-patterns-5-approaches-for-handling-this-92c651b5af56#.3wt2q99hl)
- [Using create-react-app with React Router + Express.js](https://medium.com/@patriciolpezjuri/using-create-react-app-with-react-router-express-js-8fa658bf892d#.vduybyrwa)
- http://www.reactenlightenment.com/
- [Controlled and uncontrolled form inputs in React don't have to be complicated](http://goshakkk.name/controlled-vs-uncontrolled-inputs-react/)
- https://github.com/timarney/react-faq
- [React Components, Elements, and Instances](https://reactjs.org/blog/2015/12/18/react-components-elements-and-instances.html)

Videos
- [Learn React](https://www.youtube.com/watch?v=ZkSV5IUqHMM&list=PLMve8qV_h5E8YuaoKG34145IuLRatslPU)
  - https://github.com/bradwestfall/Learn-React
- [React essentials](https://egghead.io/playlists/learn-idomatic-react-0e74405b)
- [React Fundamentals](https://egghead.io/series/react-fundamentals)
- https://egghead.io/lessons/react-react-fundamentals-development-environment-setup
- https://reactforbeginners.com/
- [Andrew Clark - Recomposing your React application at react-europe 2016](https://www.youtube.com/watch?v=zD_judE-bXk) - Higher-Order Components
- [Recompose: Override Styles & Elements Types in React](https://egghead.io/lessons/react-recompose-override-styles-elements-types-in-react?utm_content=buffer981ef&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)
- [Build Your First React.js App](https://egghead.io/courses/build-your-first-react-js-application?utm_content=bufferb4bda&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)
- [React "Aha" Moments](https://tylermcginnis.com/react-aha-moments/)
- [Leverage New Features of React 16](https://egghead.io/courses/leverage-new-features-of-react-16)

## Reference
- http://reactcheatsheet.com/
- https://github.com/timarney/react-faq
- https://gist.github.com/gaearon/7d0df4b2119af0560eec08ac427f2ea6
- http://reactpatterns.com/
- [React patterns, techniques, tips and tricks](https://github.com/vasanthk/react-bits)
- [Why you need keys for collections in React.](https://paulgray.net/keys-in-react/)

## Component lifecycle
![](https://i.imgur.com/bmfcRQmr.jpg)
- https://twitter.com/dan_abramov/status/981712092611989509
- [React.Component](https://reactjs.org/docs/react-component.html)
- [Update on Async Rendering](https://reactjs.org/blog/2018/03/27/update-on-async-rendering.html)
- [Lifecycle Simulators](https://reactarmory.com/guides/lifecycle-simulators)
- [react-lifecycle-cheatsheet](https://gist.github.com/bvaughn/923dffb2cd9504ee440791fade8db5f9) (old)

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
  - Invoked before rendering when new props or state are being received.
  - This method is not called for the initial render or when forceUpdate is used.
  - Use this as an opportunity to return false when you're certain that the transition to the new props and state will not require a component update.
- `componentWillUpdate(nextProps, nextState)`
  - Invoked immediately before rendering when new props or state are being received.
  - This method is not called for the initial render.
  - Use this as an opportunity to perform preparation before an update occurs.
- `render()`
- `componentDidUpdate(prevProps, prevState)`
  - Not called for the initial render
  - Use this as an opportunity to operate on the DOM when the component has been updated

### Unmounting
- `componentWillUnmount()`
  - Invoked immediately before a component is unmounted from the DOM
  - Perform any necessary cleanup in this method, such as invalidating timers or cleaning up any DOM elements that were created in `componentDidMount`

### Articles
- https://facebook.github.io/react/docs/component-specs.html
- http://busypeoples.github.io/post/react-component-lifecycle/
- http://javascript.tutorialhorizon.com/2014/09/13/execution-sequence-of-a-react-components-lifecycle-methods/
- [The Rules of React](https://gist.github.com/sebmarkbage/75f0838967cd003cd7f9ab938eb1958f?fbclid=IwAR2rCQxoB7Xy0LvU0Grn_BNKubIKlZRnSOAv7WiKE7bhflw-ovLV9bB8Epc#forbidden)
  - What Functions Are "Pure"?

## Refs
String refs are bad in quite a few ways:
- String refs are not composable. A wrapping component can’t “snoop” on a ref to a child if it already has an existing string ref. On the other hand, callback refs don’t have a single owner, so you can always compose them.
- String refs don’t work with static analysis like Flow. Flow can’t guess the magic that framework does to make the string ref “appear” on `this.refs`, as well as its type (which could be different). Callback refs are friendlier to static analysis.
- The owner for a string ref is determined by the currently executing component. This means that with a common “render callback” pattern (e.g. `<DataTable renderRow={this.renderRow} />`), the wrong component will own the ref (it will end up on `DataTable` instead of your component defining `renderRow`).
- String refs force React to keep track of currently executing component. This is problematic because it makes `react` module stateful, and thus causes weird errors when `react` module is duplicated in the bundle.
This is why we want to move away from them in favor of callback refs that solve all those problems.
- https://news.ycombinator.com/edit?id=12093234
- https://facebook.github.io/react/docs/refs-and-the-dom.html

## Context

```js
import React, { Component, PropTypes } from 'react';

class Parent extends Component {

  static childContextTypes = {
    foo: PropTypes.object.isRequired
  };

  getChildContext() {
    return {
      foo: this
    }

  ...
}
```

```js
import React, { Component, PropTypes } from 'react';

class Child extends Component {

  static contextTypes = {
    foo: PropTypes.object
  }
  
  render() {
    const { foo } = this.context;
    // ...
}
```
- [Reference](https://facebook.github.io/react/docs/context.html)
- [How to safely use React context](https://medium.com/@mweststrate/how-to-safely-use-react-context-b7e343eff076#.jv0dx5phc)

## Children
- [A deep dive into children in React](http://mxstbr.blog/2017/02/react-children-deepdive/)

## Performance / Debugging
### Articles
- https://facebook.github.io/react/docs/perf.html
- http://benchling.engineering/performance-engineering-with-react/
- http://benchling.engineering/deep-dive-react-perf-debugging/
- [Improve React performance with Babel](https://medium.com/doctolib-engineering/improve-react-performance-with-babel-16f1becfaa25)
- [React.js pure render performance anti-pattern](https://medium.com/@esamatti/react-js-pure-render-performance-anti-pattern-fb88c101332f)
- [Tips to optimise rendering of a set of elements in React](https://medium.com/@lavrton/how-to-optimise-rendering-of-a-set-of-elements-in-react-ad01f5b161ae)
- [Component Rendering Performance in React](https://medium.com/modus-create-front-end-development/component-rendering-performance-in-react-df859b474adc)
- [React at 60fps](https://medium.com/@okonetchnikov/react-at-60fps-4e36b8189a4c#.rlrnr2lnw)
- [Make React Fast Again [Part 1]: Performance Timeline](https://hackernoon.com/make-react-fast-again-part-1-performance-timeline-b70176a1df5f)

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

### Profiling Components with Chrome Timeline
- Add `?react_perf` to query string
- https://facebook.github.io/react/blog/2016/11/16/react-v15.4.0.html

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

## Style
- https://facebook.github.io/react/tips/inline-styles.html
- [Modular CSS with React](https://medium.com/@pioul/modular-css-with-react-61638ae9ea3e#.cgj8lrm60)
- http://glenmaddern.com/articles/css-modules
- https://speakerdeck.com/vjeux/react-css-in-js
- http://jxnblk.com/writing/posts/patterns-for-style-composition-in-react/
- [A Unified Styling Language](https://medium.com/seek-blog/a-unified-styling-language-d0c208de2660)

## Videos
- [First Class Styles – Mark Dalgleish / Front-Trends 2016](https://www.youtube.com/watch?v=KmtgJ1d4zuY&index=9&list=WL)

## Building
- Babel
  - https://github.com/loganfsmyth/babel-plugin-transform-decorators-legacy
- Webpack
  - https://medium.com/@rajaraodv/webpack-the-confusing-parts-58712f8fcad9#.m83puqt92

## Testing
### Articles
- [A step-by-step TDD approach on testing React components using Enzyme](http://thereignn.ghost.io/a-step-by-step-tdd-approach-on-testing-react-components-using-enzyme/)

### Videos
- [React Testing Cookbook](https://egghead.io/courses/react-testing-cookbook)

### Libraries
- http://facebook.github.io/jest/
- https://github.com/airbnb/enzyme

## Documentation generation
### Articles
- [Write a documentation React and ES6 project by ESDoc](http://en.blog.koba04.com/2015/06/28/esdoc-documentation-for-react-and-es6/)
- [Automating documentation for your React components](http://www.davidboyne.co.uk/2016/05/26/automating-react-documentation.html)

### Libraries
- https://github.com/reactjs/react-docgen
- https://github.com/sapegin/react-styleguidist
- https://github.com/FormidableLabs/ecology

## Auth
- https://loginflow.mxstbr.com/
- [Secure Your React and Redux App with JWT Authentication](https://auth0.com/blog/2016/01/04/secure-your-react-and-redux-app-with-jwt-authentication/)

## Progressive Web Apps
- [Progressive Web Apps with React.js: Part I — Introduction](https://medium.com/@addyosmani/progressive-web-apps-with-react-js-part-i-introduction-50679aef2b12#.wkohs4l34)

## Universal / server-side rendering (SSR)
### Articles
- https://vijayt.com/post/challenges-in-server-side-rendering-react-apps-ssr/

### Examples
- https://github.com/dimaip/server-side-rendering
- https://github.com/redfin/react-server
- https://github.com/zen-js-code/react-universal-web-apps

### Benefits
- Search Engine Optimization (SEO)
- Performance (although can have negative impact)
- Social stuff (Twitter Cards/Facebook Open Graph)
- Progressive enhancement. Use the app without JS.

### .NET
- https://github.com/aspnet/JavaScriptServices
- https://github.com/pauldotknopf/javascriptviewengine
  - https://github.com/pauldotknopf/react-aspnet-boilerplate

### Videos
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
- [React Cards](https://github.com/steos/reactcards)

## Comparison with other frameworks
- [Pros and Cons of Facebook's React vs. Web Components (Polymer)](http://programmers.stackexchange.com/questions/225400/pros-and-cons-of-facebooks-react-vs-web-components-polymer)
- [Angular 2 versus React: There Will Be Blood](https://medium.freecodecamp.com/angular-2-versus-react-there-will-be-blood-66595faafd51)
- [Opinionated Comparison of React, Angular2, and Aurelia](https://github.com/stickfigure/blog/wiki/Opinionated-Comparison-of-React%2C-Angular2%2C-and-Aurelia)
- [Introduction to Preact — a smaller, faster React alternative](https://blog.logrocket.com/introduction-to-preact-a-smaller-faster-react-alternative-ad5532eb6d79)

## Components
- See [[React Components]]

## Starter projects
- https://github.com/facebookincubator/create-react-app
  - https://github.com/jeffposnick/create-react-pwa
- https://github.com/insin/nwb
- https://github.com/mxstbr/react-boilerplate
- https://github.com/FormidableLabs/formidable-react-starter
- https://github.com/jaredpalmer/react-production-starter
- https://github.com/mozilla/neo
- https://github.com/gaearon/react-hot-boilerplate
- https://github.com/gaearon/react-hot-loader/blob/master/docs/README.md#starter-kits
- https://github.com/erikras/react-redux-universal-hot-example
- https://github.com/este/este
- [http://geowarin.github.io/redux-data-with-shasta.html](Consuming APIs with Redux, the Shasta way)
- https://github.com/ryanflorence/react-project
- https://github.com/coryhouse/react-slingshot
- https://github.com/codefoundries/UniversalRelayBoilerplate

## Electron
- [From React to an Electron app ready for production](https://medium.com/@kitze/%EF%B8%8F-from-react-to-an-electron-app-ready-for-production-a0468ecb1da3)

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