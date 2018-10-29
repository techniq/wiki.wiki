## Time-slicing
- Rendering is non-blocking - yields to user input
- Coordinate multiple updates at different priorities
- Pre-render content in the background without slowing down visible content
  - `hidden={true}`

## Suspense
- Access async data from a server as easily as sync data from memory
- Pause a component's render without blocking siblings
- Precisely control loading states to reduce jank


## `React.lazy()`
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
- `lazy`, `Suspense` available in 16.6

## `React.memo()`

## 16.6
- `lazy`, `Suspense`, `memo()`, `static contextType`
- https://reactjs.org/blog/2018/10/23/react-v-16-6.html

## 16.7
- React Hooks
- Concurrent mode

## Later
- React Cache
- Scheduler

## Videos
- [React Today and Tomorrow and 90% Cleaner React](https://www.youtube.com/watch?v=dpw9EHDh2bM)
- [90% Cleaner React - Ryan Florence - React Conf 2018](https://www.youtube.com/watch?v=wXLf18DsV-I)
- [Concurrent Rendering in React - Andrew Clark and Brian Vaughn - React Conf 2018](https://www.youtube.com/watch?v=ByBPyMBTzM0)