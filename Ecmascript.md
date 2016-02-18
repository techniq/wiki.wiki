## ES5
- [You might not need underscore](https://www.reindex.io/blog/you-might-not-need-underscore/)
- https://github.com/cht8687/You-Dont-Need-Lodash-Underscore

## ES6 / ES2015
- [Learn ES2015](http://babeljs.io/docs/learn-es2015/) / [Features](https://github.com/lukehoban/es6features)
- [You might not need lodash/underscore](https://www.reindex.io/blog/you-might-not-need-underscore/)
- [Compatibility table](http://kangax.github.io/compat-table/es6/)

## First or default
Using Array destructuring
```js
let [foo] = ['one item array'];
// foo === 'one item array'
```

## ES6 shallow copy/clone
```js
var original = new SomeClass(/*...*/);
var clone = Object.assign(Object.create(original), original);
```
- http://codepen.io/techniq/pen/qdZeZm