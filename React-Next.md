## [React 16.x Roadmap](https://reactjs.org/blog/2018/11/27/react-16-roadmap.html)

## `Suspense` and `React.lazy()` <sub>16.6</sub>
Code-splitting with loading state

```jsx
import React from 'react';
import Chart from './Chart';

function App() {
  return (
    <div>
      <Chart />
    </div>
  )
}
```
becomes
```jsx
import React, { lazy, Suspense } from 'react';
const Chart = lazy(() => import('./Chart'));

function App() {
  return (
    <Suspense fallback={<SomeLoader />}> {/* Anywhere up the tree, can have many */}
      <div>
        <Chart />
      </div>
    </Suspense>
  )
}
```

- https://reactjs.org/blog/2018/10/23/react-v-16-6.html#reactlazy-code-splitting-with-suspense

### Videos
- [Moving To Suspense - Jared Palmer - React Conf 2018](https://www.youtube.com/watch?v=SCQgE4mTnjU)

## `React.memo()` <sub>16.6</sub>
Like `PureComponent` or `shouldComponentUpdate` or function component

```jsx
function MyComponent(props) {
  /* only rerenders if props change */
};

export default React.memo(MyComponent)
```
- https://reactjs.org/blog/2018/10/23/react-v-16-6.html#reactmemo

## `static contextType` <sub>16.6</sub>

## React Profiler
- [Introducing the React Profiler](https://reactjs.org/blog/2018/09/10/introducing-the-react-profiler.html)

## React Hooks <sub>16.7</sub>
### Articles
- [Introducing Hooks](https://reactjs.org/docs/hooks-intro.html)
- [Making Sense of React Hooks](https://medium.com/@dan_abramov/making-sense-of-react-hooks-fdbde8803889)
- [Getting Started with React Hooks](https://scotch.io/tutorials/getting-started-with-react-hooks)
- [React hooks: not magic, just arrays](https://medium.com/@ryardley/react-hooks-not-magic-just-arrays-cd4f1857236e)
- [How to convert withRouter to a React Hook](https://medium.com/@Charles_Stover/how-to-convert-withrouter-to-a-react-hook-19bb02a29ed6)
- [Writing Custom React Hooks for GraphQL](https://medium.com/open-graphql/react-hooks-for-graphql-3fa8ebdd6c62)
- [When to useMemo and useCallback](https://kentcdodds.com/blog/usememo-and-usecallback)
- [A Closer Look at React Memoize Hooks: useRef, useCallback, and useMemo](https://www.codebeast.dev/react-memoize-hooks-useRef-useCallback-useMemo/)

### Examples
- [Hooks.guide](https://www.hooks.guide/) - Collection of React hooks curated by the community
- https://usehooks.com/
- https://github.com/streamich/react-use
- https://github.com/kitze/react-hanger
- https://github.com/glauberfc/awesome-hooks
- https://github.com/rehooks/awesome-react-hooks
- https://nikgraf.github.io/react-hooks/
- [Form input](https://codesandbox.io/embed/9kwyzy0y4?codemirror=1)
- [react-hooks-and-suspense-egghead-playlist](https://codesandbox.io/embed/github/kentcdodds/react-hooks-and-suspense-egghead-playlist?codemirror=1)
  - https://github.com/kentcdodds/react-hooks-and-suspense-egghead-playlist/tree/master/src/lessons
- https://github.com/latviancoder/hooks-by-example
- https://github.com/xxhomey19/use-undo
- https://github.com/dai-shi/react-hooks-render-props
- [Making setInterval Declarative with React Hooks](https://overreacted.io/making-setinterval-declarative-with-react-hooks/)
  - https://github.com/siddharthkp/use-timeout

#### Fetch
- [React Suspense with the Fetch API](https://medium.com/@Charles_Stover/react-suspense-with-the-fetch-api-a1b7369b0469)
  - https://github.com/CharlesStover/fetch-suspense
- https://www.robinwieruch.de/react-hooks-fetch-data/
- [Warn for bad useEffect return value](https://github.com/facebook/react/pull/14069)
- https://github.com/mauricedb/use-abortable-fetch
- https://github.com/aiven715/promise-hook
- https://github.com/slorber/react-async-hook

#### Component size
- [@rehooks/component-size](https://github.com/rehooks/component-size)
- [use-resize-observer](https://github.com/ZeeCoder/use-resize-observer)
- Port @vx/responsive's [ParentSize](https://github.com/hshoff/vx/blob/adbd586bfcb6711bf1350d0469bee5eec96a02ab/packages/vx-responsive/src/components/ParentSize.js)

### Hook as Render Prop component
```jsx
const Query = ({ children, ...props }) => children(useQuery(props))
```

### Is mounted hook
```jsx
function useMounted() {
  const ref = useRef(false);
  useEffect(() => {
    ref.current = true;
    return () => (ref.current = false);
  }, []);
  return ref.current;
}
```

### usePrevious hook
```jsx
function usePrevious(value) {
  const ref = useRef();
  useEffect(() => {
    ref.current = value
  });
  return ref.current;
}
```
- https://egghead.io/lessons/react-track-values-over-the-course-of-renders-with-react-useref-in-a-custom-useprevious-hook

### useEffectAfterMount
```jsx
function useEffectAfterMount(cb, dependencies) {
  const justMounted = useRef(true);
  useEffect(
    () => {
      if (!justMounted.current) {
        return cb();
      }
      justMounted.current.false
    },
    dependencies
  )
}
```
- https://youtu.be/415EfGPuhSo?list=PLV5CVI1eNcJgCrPH_e6d57KRUTiDZgs0u&t=1427

### Videos 
- [React Today and Tomorrow and 90% Cleaner React](https://www.youtube.com/watch?v=dpw9EHDh2bM)
- [90% Cleaner React - Ryan Florence - React Conf 2018](https://www.youtube.com/watch?v=wXLf18DsV-I)
- [React Hooks and Suspense](https://egghead.io/playlists/react-hooks-and-suspense-650307f2)
- [Safely setState on a Mounted React Component through the useEffect Hook](https://egghead.io/lessons/react-safely-setstate-on-a-mounted-react-component-through-the-useeffect-hook)

## React Concurrent <sub>16.7</sub>

### Time-slicing
- Rendering is non-blocking - yields to user input
- Coordinate multiple updates at different priorities
- Pre-render content in the background without slowing down visible content
  - `hidden={true}`

### Suspense
- Access async data from a server as easily as sync data from memory
- Pause a component's render without blocking siblings
- Precisely control loading states to reduce jank

### Videos
- [Concurrent Rendering in React - Andrew Clark and Brian Vaughn - React Conf 2018](https://www.youtube.com/watch?v=ByBPyMBTzM0)

## Later <sub>16.7+</sub>
- React Cache
- Scheduler