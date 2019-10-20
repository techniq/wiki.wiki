- [TypeScript Deep Dive](https://github.com/basarat/typescript-book)
- [TypeScript Evolution](https://blog.mariusschulz.com/series/typescript-evolution)
- http://typedoc.org/
- https://definitelytyped.org/guides/best-practices.html
- [Announcing TypeScript 3.0](https://blogs.msdn.microsoft.com/typescript/2018/07/30/announcing-typescript-3-0/)
- [https://github.com/joonhocho/tsdef] - TypeScript common pattern shortcut definitions / utility gist library

## Guidelines / Best Practices
- https://github.com/palmerhq/typescript

## Videos
- [Advanced Static Types in TypeScript](https://egghead.io/courses/advanced-static-types-in-typescript)

## Getting Started
- [Creating a TypeScript library with a minimal setup](https://michalzalecki.com/creating-typescript-library-with-a-minimal-setup/)
- [TypeScript in 5 minutes](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)
- [The 30-second guide to publishing a TypeScript package to NPM](https://medium.com/cameron-nokes/the-30-second-guide-to-publishing-a-typescript-package-to-npm-89d93ff7bccd)
- [Step by step: Building and publishing an NPM Typescript package.](https://itnext.io/step-by-step-building-and-publishing-an-npm-typescript-package-44fe7164964c)

## Babel
- [TypeScript and Babel 7](https://blogs.msdn.microsoft.com/typescript/2018/08/27/typescript-and-babel-7/)
- [TypeScript With Babel: A Beautiful Marriage](https://iamturns.com/typescript-babel/)
- https://github.com/Microsoft/TypeScript-Babel-Starter
- [How to set up Typescript with Babel and Webpack](https://medium.com/@francesco.agnoletto/how-to-set-up-typescript-with-babel-and-webpack-6fba1b6e72d5)
- [Babel 7 + TypeScript](http://artsy.github.io/blog/2017/11/27/Babel-7-and-TypeScript/)

## Built-In Type Declarations
- [TypeScript 2.0: Built-In Type Declarations](https://blog.mariusschulz.com/2016/11/25/typescript-2-0-built-in-type-declarations)
- [lib.d.ts](https://basarat.gitbooks.io/typescript/docs/types/lib.d.ts.html)
- https://github.com/Microsoft/TypeScript/tree/master/lib


## Articles
- [TypeScript Type vs Interface](https://www.educba.com/typescript-type-vs-interface/)

## Type check
- [Why does 'instanceof' in TypeScript give me the error “'Foo' only refers to a type, but is being used as a value here.”?](https://stackoverflow.com/questions/46703364/why-does-instanceof-in-typescript-give-me-the-error-foo-only-refers-to-a-ty)
- [Interface type check with Typescript](https://stackoverflow.com/questions/14425568/interface-type-check-with-typescript)
- [Type Checking in TypesSript](https://aliolicode.com/2016/04/23/type-checking-typescript/)
- [Type Queries and typeof in TypeScript](https://blog.mariusschulz.com/2016/05/31/type-queries-and-typeof-in-typescript)
- https://basarat.gitbooks.io/typescript/docs/types/typeGuard.html
- [TypeScript: Type predicates](https://fettblog.eu/typescript-type-predicates/)

## `keyof`
- https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html
- [TypeScript 2.1: keyof and Lookup Types](https://blog.mariusschulz.com/2017/01/06/typescript-2-1-keyof-and-lookup-types)
- [nameof operator](https://schneidenbach.gitbooks.io/typescript-cookbook/nameof-operator.html)

## `Partial<T>`
- [Getting To Know The Partial Type in TypeScript](https://netbasal.com/getting-to-know-the-partial-type-in-typescript-ecfcfbc87cb6)

## `Readonly<T>`
- https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html

## `Record <T>`
- https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html

## `Readonly<T>`
- https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html

## `Pick<T>`
- https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html

## `Deferred<T>`
- https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html

## `Proxify<T>`
- https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html

## `Omit<T>`
Remove properties `K` from `T`.
```tsx
export type Omit<T, K extends keyof T> = Pick<T, Exclude<keyof T, K>>;
// or
export type Omit<T, K extends keyof any> = T extends any ? Pick<T, Exclude<keyof T, K>> : never;
// or 
import { Omit } from '@material-ui/core';
```
- https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-8.html
- https://github.com/mui-org/material-ui/blob/master/packages/material-ui/src/index.d.ts#L46
- [Typescript: Omit And Projection Types](http://ideasintosoftware.com/typescript-advanced-tricks/)

## Parameters
Obtain the parameters of a function type in a tuple
- https://stackoverflow.com/a/51851844/191902
- https://github.com/Microsoft/TypeScript/blob/v3.3.1/lib/lib.es5.d.ts#L1471-L1474

## Functions
- https://www.typescriptlang.org/docs/handbook/functions.html

## Generics
- https://www.typescriptlang.org/docs/handbook/generics.html
- [Typescript — Generics and overloads](https://medium.com/@wittydeveloper/typescript-generics-and-overloads-999679d121cf)
- [material-ui's PropsOf](https://github.com/mui-org/material-ui/blob/83adb95e594d7799b5f399a824f0d72f749ba349/packages/material-ui/src/index.d.ts#L5)
- [JSX Typescript support](http://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-9.html)
- [Typescript Generics for React Components](https://www.mojotech.com/blog/typescript-generic-react-components/)
- [Generic Type Arguments in JSX Elements](https://www.dylanpaulus.com/react/typescript/2018/06/02/generic-jsx-type-argument/)

## Lazy Object Literal Initialization
```jsx
let foo = {/* ... */} as Foo;
foo.bar = 123;
```
- [Reference](https://basarat.gitbooks.io/typescript/docs/tips/lazyObjectLiteralInitialization.html)

## React
- [Typescript - JSX](https://www.typescriptlang.org/docs/handbook/jsx.html)
- [Create React App - Adding TypeScript](https://facebook.github.io/create-react-app/docs/adding-typescript)
- [Best practices for using Typescript with React](https://medium.freecodecamp.org/effective-use-of-typescript-with-react-3a1389b6072a)
- [Hello React and TypeScript](https://charleslbryant.gitbooks.io/hello-react-and-typescript/)
- [Ultimate React Component Patterns with Typescript 2.8](https://levelup.gitconnected.com/ultimate-react-component-patterns-with-typescript-2-8-82990c516935)
- [react-typescript-cheatsheet](https://github.com/sw-yx/react-typescript-cheatsheet)
- https://github.com/Lemoncode/react-typescript-samples
- [10++ TypeScript Pro tips/patterns with (or without) React](https://medium.com/@martin_hotell/10-typescript-pro-tips-patterns-with-or-without-react-5799488d6680)

### Hooks
- [TypeScript and React: Hooks](https://fettblog.eu/typescript-react/hooks/)

#### `useState`
Do not add functions to initial state value:
```jsx
const [state, setState] = useState<FooState>({
  doSomething: () => {
    // `state` will be stale
  }
  // ...
});
```
instead, attach it on every render
```jsx
const [state, setState] = useState<FooState>({
  // ...
} as FooState);
state.doSomething = () => { /* ... */ }
```
- [Example](https://github.com/techniq/react-fetch-component/blob/master/src/Fetch.js#L42-L43)

### Types
- ReactElement / ReactElement Factory
- ReactNode
- ReactComponent
- JSX.Element
- [React (Virtual) DOM Terminology](https://react-cn.github.io/react/docs/glossary.html)
- https://www.typescriptlang.org/docs/handbook/jsx.html
- [typescript and react types](http://appddeevvmeanderings.blogspot.com/2017/10/typescript-and-react-types.html)

```
React.ComponentType<P> is an alias for React.StatelessComponent<P> | React.ClassComponent<P>
```

## One or other prop
```tsx
interface MessageBasics {
  timestamp?: number;
  /* more general properties here */
}
interface MessageWithText extends MessageBasics {
  text: string;
}
interface MessageWithAttachment extends MessageBasics {
  attachment: Attachment;
}
type Message = MessageWithText | MessageWithAttachment;
```
- https://stackoverflow.com/questions/37688318/typescript-interface-possible-to-make-one-or-the-other-properties-required

### defaultProps
- [Better support for 'defaultProps' in JSX](https://github.com/Microsoft/TypeScript/issues/23812)
  - https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-0.html
- [[typescript] Fix with* injectors ignoring defaultProps](https://github.com/mui-org/material-ui/pull/12673)
- [React, TypeScript and defaultProps dilemma](https://medium.com/@martin_hotell/react-typescript-and-defaultprops-dilemma-ca7f81c661c7)
- [Stateless components and defaultProps bug](https://github.com/Microsoft/TypeScript/issues/27425#issuecomment-473848082)
- [[react]: defaultProps doesn't work when FunctionalComponent<P> is used](https://github.com/DefinitelyTyped/DefinitelyTyped/issues/30695#issuecomment-440933780)

### children / Render Props
- [React children composition patterns with TypeScript](https://medium.com/@martin_hotell/react-children-composition-patterns-with-typescript-56dfc8923c64)
- [React Render Props with TypeScript](https://rjzaworski.com/2018/08/react-render-props-with-typescript)
- [React Render Props in TypeScript](https://medium.com/@jrwebdev/react-render-props-in-typescript-b561b00bc67c)

### Higher-Order Components
- [React Higher-Order Components in TypeScript](https://medium.com/@jrwebdev/react-higher-order-component-patterns-in-typescript-42278f7590fb)
- [React Higher-Order Components (HOC) using TypeScript](https://www.triplet.fi/blog/react-higher-order-components-hoc-using-typescript/)
- [Typing HoCs](https://paulgray.net/how-to-type-hocs/) - Writing type signatures for Higher Order Components
- [material-ui's PropInjector](https://github.com/mui-org/material-ui/blob/master/packages/material-ui/src/index.d.ts#L64-L75)
  - [withTheme usage](https://github.com/mui-org/material-ui/blob/33b82454c9895a54e017e9d3c4a780b03e4ceb01/packages/material-ui/src/styles/withTheme.d.ts

### Refs
- [React Refs with TypeScript](https://medium.com/@martin_hotell/react-refs-with-typescript-a32d56c4d315)

### React Router
- [Routing with typed parameters and injected properties](https://riptutorial.com/react-router/example/30228/routing-with-typed-parameters-and-injected-properties)

### Videos
- [Using Typescript in React](https://www.youtube.com/watch?v=OkIDr8QSrLg)

### Hooks
- [Using React Hooks with TypeScript](https://blog.usejournal.com/using-react-hooks-with-typescript-aae6c7b2a3a9)
- [Add type definitions for the proposed React Hooks API](https://github.com/DefinitelyTyped/DefinitelyTyped/pull/30057)

### Inputs


```jsx
interface Props = {
}

interface State = {
  email: string;
  name: string;
}

class Form extends React.Component<Props, State> {
  state: State = {
    email: '',
    name: ''
  }

  handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const { name, value }: any = e.target;
    // const { name, value }: { name: keyof State; value: string } = e.target;

    this.setState({
      [name]: value
    });
  }

  render() {
    <input name="name" value={name} onChange={this.handleChange} />
  }
}
```
- https://www.youtube.com/watch?v=OkIDr8QSrLg
- https://stackoverflow.com/a/49820103/191902

### Useful React index.d.ts types
```jsx
// Types
type ReactType<P = any> = string | ComponentType<P>;
type ComponentType<P = {}> = ComponentClass<P> | StatelessComponent<P>;

// Refs
interface RefObject<T> {
  readonly current: T | null;
}
type Ref<T> = string | { bivarianceHack(instance: T | null): any }["bivarianceHack"] | RefObject<T>;

// Nodes
interface ReactElement<P> {
  type: string | ComponentClass<P> | SFC<P>;
  props: P;
  key: Key | null;
}
type ReactText = string | number;
type ReactChild = ReactElement<any> | ReactText;

interface ReactNodeArray extends Array<ReactNode> {}
type ReactFragment = {} | ReactNodeArray;
type ReactNode = ReactChild | ReactFragment | ReactPortal | boolean | null | undefined;

React.HTMLProps<HTMLDivElement>;
```

### Material-UI
- https://material-ui.com/guides/typescript/

## Node
- [Debugging Node.js apps in TypeScript with Visual Studio Code](https://fettblog.eu/typescript-node-visual-studio-code/)