## Articles
- [Frameworks without the framework: why didn't we think of this sooner?](https://svelte.dev/blog/frameworks-without-the-framework)
- [Svelte 3: Rethinking reactivity](https://svelte.dev/blog/svelte-3-rethinking-reactivity)
- [Write less code](https://svelte.dev/blog/write-less-code)
- [What is Svelte: The trust about Svelte](https://gist.github.com/Rich-Harris/0f910048478c2a6505d1c32185b61934)
- [What I Like About Writing Styles with Svelte](https://css-tricks.com/what-i-like-about-writing-styles-with-svelte/)
- [Getting Acquainted With Svelte, the New Framework on the Block](https://css-tricks.com/getting-acquainted-with-svelte-the-new-framework-on-the-block/)
- [Consuming an API in Svelte](https://dev.to/blazephoenix/consuming-an-api-in-svelte-5181)
- [How to pass a Svelte component to another Svelte component](https://linguinecode.com/post/how-to-pass-a-svelte-component-to-another-svelte-component)
- [Yes but does it scale?](https://github.com/sveltejs/svelte/issues/2546)
- [How Does Svelte Actually Work? part 1](https://dev.to/zev/how-does-svelte-actually-work-part-1-j9m)
- [Lazy Loading Images in Svelte](https://dev.to/collardeau/lazy-loading-images-in-svelte-1mk6)
- [Tips for writing great Svelte tests](https://dev.to/d_ir/tips-for-writing-great-svelte-tests-447h)
- [Micro Svelte compiler (naive clone)](https://github.com/joshnuss/micro-svelte-compiler)
- [Svelte Reactivity Gotchas + Solutions](https://dev.to/isaachagoel/svelte-reactivity-gotchas-solutions-if-you-re-using-svelte-in-production-you-should-read-this-3oj3)

## Videos
- [Rich Harris - Rethinking reactivity](https://www.youtube.com/watch?v=AdNJ3fydeao)
- [Svelte 3 Reaction & QuickStart Tutorial](https://www.youtube.com/watch?v=043h4ugAj4c)
- [Svelte Society Day 2020: Rich Harris: Frequently Asked Questions](https://www.youtube.com/watch?v=luM5uobewhA)
- [Svelte Society Day 2020 - Shawn 'swyx' Wang: Data Fetching For Developers Who Are New to Svelte...](https://www.youtube.com/watch?v=_K7LRy6IP_4)
- [Svelte and D3 - Matthias Stahl @ Svelte Society Stockholm](https://www.youtube.com/watch?v=bnd64ZrHC0U)

## Pros
- No runtime dependencies (compiler only)
- Smaller bundles
  - Can be more than 10x smaller than React helped by no runtime and tree shaking
  - Better initial loading when bundle splitting (no runtime)
- Performance 
  - Truly reactive
    - No virtual DOM unnecessary re-renders (or need for memoization)
    - Simplified state management (no `useState()` / `useEffect()` hooks, mostly just [reactive assignments](https://svelte.dev/examples#reactive-assignments) or prefix with `$: ...` for [reactive declarations](https://svelte.dev/examples#reactive-declarations)
    - Typically in React you have to bypass rendering to do things performantly
      - https://www.react-spring.io/docs/props/performance
      - https://www.framer.com/api/motion/#motionvalue
      - https://recoiljs.org/
      - https://github.com/react-spring/zustand
- Batteries included
  - Styling
    - Scoped styles (ala CSS modules)
    - Conditional [class names](https://svelte.dev/docs#class_name) (ala [clsx](https://www.npmjs.com/package/clsx))
    - Leverages CSS variables ([rfc](https://github.com/sveltejs/rfcs/pull/13))
      - [svelte-css-vars](https://github.com/kaisermann/svelte-css-vars)
  - `svelte/transition`
    - `fade`, `fly`, `slide`, [crossfade](https://svelte.dev/tutorial/animate), [custom](https://svelte.dev/tutorial/custom-js-transitions)
  - `svelte/animate`
    - [flip](https://svelte.dev/tutorial/animate)
  - `svelte/motion` (`tweened` / `spring`) (ala react-spring)
  - [Stores](https://svelte.dev/examples#writable-stores) (aka rxjs observables / redux)
  - [Dimension bindings](https://svelte.dev/examples#dimensions) instead of `react-use-measure` (not all cases though)
- Less abstraction
  - Event support without [SyntheticEvent](https://reactjs.org/docs/events.html) and direct support for custom events (React typically [recommends](https://stackoverflow.com/questions/21951734/react-js-custom-events-for-communicating-with-parent-nodes) using a callback or have to use DOM ref / addEventListener)
  - Support multiple "children" in components, slots, etc (no need for `React.Fragment` / `<></>` wrappers)
- Faster / smaller initial projects
  - Svelte:
    - `npx degit sveltejs/template my-svelte-project` / `npm install`
    - > added 87 packages from 128 contributors and audited 87 packages in 2.752s
  - React
    - `npx create-react-app my-app`
    - > added 1631 packages from 799 contributors and audited 1631 packages in 50.673s
    - Includes jest/testing, typescript,  so not exactly the same
- Can conditionally use stores, unlike useState() due to [Rules of Hooks](https://reactjs.org/docs/hooks-rules.html)
- Supports [Server-Side Rendering](https://svelte.dev/docs#Server-side_component_API) (SSR)
  - [Sapper](https://sapper.svelte.dev/) and [Routify](https://routify.dev/) (aka `Next.js`)
- Support being compiled as a [Web Component](https://svelte.dev/docs#Custom_element_API)
- [Prettier support](https://github.com/sveltejs/prettier-plugin-svelte)
- [MDX](https://mdsvex.com/) support
- Not Facebook backed (also a Con)

## Cons
- Typescript WIP (but getting [close](https://github.com/sveltejs/svelte/issues/4518#issuecomment-650635007))
  - https://github.com/sveltejs/language-tools/blob/master/packages/svelte-vscode/docs/preprocessors/typescript.md)
  - No `svelte.d.ts` (like [react.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/types/react/index.d.ts))
    - Handle template syntax (ex. `{#each items as item, i }`)
  - Official template ([wip](https://github.com/dummdidumm/template))
    - https://github.com/sveltejs/svelte/issues/5016
    - https://github.com/orta/svelte-ts-template-example/blob/master/scripts/setupTypeScript.js
- Ecosystem size compared to React
  - Material-UI
    - [svelte-mui](https://svelte-mui.ibbf.ru/)
    - [smelte](https://smeltejs.com/) - Based on Tailwind CSS
    - [svelte-material-ui](https://sveltematerialui.com/)
    - [svelte-toolbox](https://github.com/svelte-toolbox/svelte-toolbox)
    - [svelte-materialify](https://svelte-materialify.vercel.app/)
  - vx
    - [svg chart examples](https://svelte.dev/examples#area-chart)
    - [LayerCake](https://layercake.graphics/)
    - [pancake](https://pancake-charts.surge.sh/)
      - [A new technique for making responsive, JavaScript-free charts](https://dev.to/richharris/a-new-technique-for-making-responsive-javascript-free-charts-gmp)
      - [Stacked Bar Chart](https://svelte.dev/repl/ab2d2c6e43e041bfa35cf4cb649b1ee9?version=3.18.1)
    - [svelte-frappe-charts](https://github.com/himynameisdave/svelte-frappe-charts)
    - [svelte-fusioncharts](https://fusioncharts.github.io/svelte-fusioncharts)
  - mui-table
    - [svelte-table](https://github.com/dasDaniel/svelte-table)
  - react-router
    - https://github.com/EmilTholin/svelte-routing
    - https://github.com/sveltech/routify
    - https://sapper.svelte.dev/
    - https://github.com/lyohaplotinka/svelte-easyroute
    - https://svelte-router.now.sh/
    - https://github.com/jorgegorka/svelte-router
    - https://github.com/AlexxNB/tinro
  - styled-system
    - [svelte-styled-system](https://github.com/manuschillerdev/svelte-styled-system)
    - [Codesandbox example](https://codesandbox.io/s/rr80qqxx0o?file=/App.svelte:12-412)
  - https://madewithsvelte.com/
    - https://madewithsvelte.com/ui-library
    - https://madewithsvelte.com/ui-component
- [Logic blocks](https://svelte.dev/examples#if-blocks), [Events](https://svelte.dev/examples#dom-events), and [Bindings](https://svelte.dev/examples#text-inputs) feel a little Angular/Vue-ish, but coming around
  - 2-way binding...
- Lifecycle methods ([onMount()](https://svelte.dev/examples#onmount), `onDestory()`, `beforeUpdate()`, `afterUpdate()`, `tick()`)
- No Error Boundaries (React: `componentDidCatch(error, info)`).
  - https://github.com/sveltejs/svelte/issues/1096
  - https://github.com/sveltejs/rfcs/pull/11
- DevTools
  - https://chrome.google.com/webstore/search/svelte
  - Less of a need since compiled away?  Profiler in React is useful
- Only [HTML comments](https://svelte.dev/docs#Comments) inside components (javascript / css comments allowed though)
  - Difficult to comment out or explain an attribute
- No Suspense / [Concurrent Mode](https://reactjs.org/docs/concurrent-mode-intro.html) like React has coming
  - May not be [needed](https://youtu.be/AdNJ3fydeao?t=1083)

## React Comparison
- [Props](https://svelte.dev/examples#declaring-props) are just exported variables
- `{props.children}` = `<slot />`
  - Also has [named slots](https://svelte.dev/tutorial/named-slots) and [slot props](https://svelte.dev/tutorial/slot-props)
- Render a component dynamically using [<svelte:component this={currentSelection.component} />](https://svelte.dev/docs#svelte_component)
- Function `props` = [$$props](https://svelte.dev/docs#Attributes_and_props)
  - See also `$$restProps`
- Prop strings can contain expressions
  - Svelte: ```<div style="background: {color}" />```
  - React: ```<div style={`background: ${color}`} />``` 
- Similar context (no `<Provider>` required, just `setContext()` and available to all children with `getContext()` (with same `key`)
- No hooks, but can leverage:
  - [slot props](https://svelte.dev/tutorial/slot-props) (similar to render props)
  - [actions](https://svelte.dev/examples#actions)
  - [stores](https://svelte.dev/tutorial/writable-stores)
  - https://github.com/joshnuss/react-hooks-in-svelte
- `ref={ref}` = [bind:this](https://svelte.dev/docs#bind_element)
- Svelte has [component events](https://svelte.dev/tutorial/component-events) via `createEventDispatcher` and [event forwarding](https://svelte.dev/tutorial/event-forwarding)
- Keys
  - [Svelte](https://svelte.dev/tutorial/keyed-each-blocks):
    ```js
      {#each things as thing (thing.id)}
	    <Thing current={thing.color}/>
      {/each}
    ```
  - React:
    ```jsx
      things.map(thing => (
        <Thing current={thing.color} key={thing.id} />
      ))
    ```
- Standard HTML properties
  - DOM props are not camelCased like [React](https://reactjs.org/docs/dom-elements.html)
    - ex. `<path stroke-width={10} />` instead of `<path strokeWidth={10} />`
  - `style` is string (just HTML) and not an object with camelCases names and quoted values
    - Likely better performance as well with less GC of objects, etc
  - `class` instead of `className` just HTML
- Events are bound with `on:eventname` instead of `onEventName`
  - ex. `<button on:click={e => ...} />` instead of `<button onClick={e => ...} />`
- Svelte can only have a single component per file (but can have named exports)
  - Filename = ComponentName
- [Twitter thread with examples](https://twitter.com/lihautan/status/1280887815144738816)
- [svelte-adapter](https://github.com/pngwn/svelte-adapter)
- [Tailwind UI dropdown menu - React vs Svelte](https://codechips.me/tailwind-ui-react-vs-svelte/)
- [Adam Rackis twitter thread](https://twitter.com/AdamRackis/status/1319672378381697024)
- [macOS Web: Why I moved from React to Svelte](https://www.puruvj.dev/blog/macos-react-to-svelte)
- [How is Svelte different than React?](https://www.newline.co/@joshnuss/how-is-svelte-different-than-react--05ade631)
- https://component-party.dev/

## Components
- Collections
  - https://smeltejs.com/
  - https://svelte-mui.vercel.app/
  - https://sveltematerialui.com/
  - https://svelte-materialify.vercel.app/
  - https://carbon-svelte.vercel.app/
  - https://svelte-atoms.web.app/
  - https://illright.github.io/attractions/
  - https://github.com/stephane-vanraes/renderless-svelte
  - https://github.com/material-svelte/material-svelte

- [IntersectionObserver](https://github.com/sveltejs/svelte/blob/master/site/src/components/IntersectionObserver.svelte) ([also](https://css-tricks.com/getting-acquainted-with-svelte-the-new-framework-on-the-block/))
- [Scoller](https://github.com/sveltejs/svelte-scroller)
- [VirtualList](https://github.com/sveltejs/svelte-virtual-list)
- [svelte-moveable](https://github.com/daybrush/moveable/tree/master/packages/svelte-moveable)
- [svelte-selecto](https://github.com/daybrush/selecto/tree/master/packages/svelte-selecto)
- [svelte-routing](https://github.com/EmilTholin/svelte-routing)
- [svelte-grid](https://svelte-grid.now.sh/)
  - https://svelte.dev/repl/2cf339cc1dc14223a1457e386195e52d?version=3.7.1
- [svelte-sortable-list](https://github.com/brunomolteni/svelte-sortable-list)
- [svelte-calendar](https://6edesign.github.io/svelte-calendar/)
- https://github.com/keithj2780/svelte-calendar
- [svelte-data-grid](https://github.com/bsssshhhhhhh/svelte-data-grid)
- https://sveltekit.now.sh/
- http://simple-svelte-autocomplete.surge.sh/
- https://github.com/trbrc/svelte-inspect
- [svelte-waypoint](https://github.com/matyunya/svelte-waypoint)
- [svelte-image](https://github.com/matyunya/svelte-image)
- https://github.com/ANovokmet/svelte-gantt
- https://svelte-atoms.web.app/
- Other
  - Web Components
    - https://weightless.dev/ - Looks abandoned
  - CSS only
    - https://tailwindcss.com/
      - Setup:
        - https://github.com/tailwindcss/setup-examples/tree/master/examples/svelte
        - https://dev.to/sarioglu/using-svelte-with-tailwindcss-a-better-approach-47ph
        - https://dev.to/inalbant/a-simpler-way-to-add-tailwindcss-to-your-svelte-project-11ja
        - https://github.com/sarioglu/svelte-tailwindcss-template
      - https://tailwindcomponents.com/
    - https://www.bonsaicss.com/
    - https://native-elements.dev/
    - https://andybrewer.github.io/mvp/
    - https://materializecss.com/
    - https://github.com/finnhvman/matter

## Stores
- [Undo/redo](https://svelte.dev/repl/e8f557a785da42d686722620cd2750b8?version=3.12.1)
- [Svelte custom stores: get the most for your $](https://monad.fi/en/svelte-custom-stores/)

## Actions
- [Pannable](https://svelte.dev/examples#actions)
- https://github.com/isaacHagoel/svelte-dnd-action
- [Draggable](https://svelte.dev/repl/7c9964de18604b2582ddd844cebdf218?version=3.15.0)
- [Click Outside](https://svelte.dev/repl/21cee4495d0b49f69e8b13b7af0c9a4c?version=3.24.1)
- [IntersectionObservable](https://svelte.dev/repl/ffa8bc7706c444d0b33275d3227aa94d?version=3.24.1)
- [selectTextOnFocus and blurOnEscape](https://svelte.dev/repl/b4db6313dfeb4b50871a9b43398a6952?version=3.16.7)
- [validate input](https://svelte.dev/repl/201c420c3406424e87388a948efaa5eb?version=3.23.2)
- [fetch / form submit](https://svelte.dev/repl/167e7c7a05844e3dab686b4257641d73?version=3.23.2)
- [autoresize textarea](https://svelte.dev/repl/ead0f1fcd2d4402bbbd64eca1d665341?version=3.23.2)
- [tilt](https://svelte.dev/repl/7b23ad9d2693424482cd411b0378b55b?version=3.24.1)
- [nudgeable](https://gist.github.com/rikschennink/7b953848db8e7cb2951fde534812c677)
- [RFC for adding built-in actions](https://github.com/sveltejs/rfcs/pull/24)
- https://github.com/sw-yx/svelte-actions
- [8-direction resize](https://svelte.dev/repl/8b974ea483c648fba362a1e9f3dbc29f?version=3.37.0)

## Examples

- https://svelte-community.netlify.app/showcase/
- [Expansion Panels using bind:group](https://svelte.dev/repl/d8971c5165804294972fd7356f6e39ce?version=3.15.0)
- Fetching Data
  - https://svelte.dev/tutorial/await-blocks
  - https://svelte-recipes.netlify.app/components/
  - https://svelte.dev/repl/16e48fadc6ac4f21aa9a6befc3bde66d?version=3.3.0
  - https://svelte.dev/repl/a8d0c3c32afc4dc8b839ac85957da709?version=3.3.0
  - https://github.com/sw-yx/svelte-data-fetching
- [Stopwatch](https://svelte.dev/repl/591aff801e1d47498afdc2738fea4485?version=3.32.2)