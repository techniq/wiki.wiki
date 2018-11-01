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
- [React Suspense with the Fetch API](https://medium.com/@Charles_Stover/react-suspense-with-the-fetch-api-a1b7369b0469)
  - https://github.com/CharlesStover/fetch-suspense
- [How to convert withRouter to a React Hook](https://medium.com/@Charles_Stover/how-to-convert-withrouter-to-a-react-hook-19bb02a29ed6)
- [Writing Custom React Hooks for GraphQL](https://medium.com/open-graphql/react-hooks-for-graphql-3fa8ebdd6c62)

### Videos 
- [React Today and Tomorrow and 90% Cleaner React](https://www.youtube.com/watch?v=dpw9EHDh2bM)
- [90% Cleaner React - Ryan Florence - React Conf 2018](https://www.youtube.com/watch?v=wXLf18DsV-I)

- Coming in 16.7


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