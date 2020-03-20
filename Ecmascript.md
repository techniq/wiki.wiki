- https://github.com/ericelliott/essential-javascript-links

## ES5
- [A re-introduction to JavaScript (JS tutorial)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript)
- [You might not need underscore](https://www.reindex.io/blog/you-might-not-need-underscore/)
- [You might not need lodash/underscore](https://www.reindex.io/blog/you-might-not-need-underscore/)
- https://github.com/cht8687/You-Dont-Need-Lodash-Underscore

## ES6 / ES2015

### Compatibility
  - [Browsers](http://kangax.github.io/compat-table/es6/)
  - [Node](http://node.green/)

### Overview
- [Learn ES2015](http://babeljs.io/docs/learn-es2015/) / [Features](https://github.com/lukehoban/es6features)
- https://ponyfoo.com/articles/all-aboard-the-es6-javascript-train
- https://github.com/DrkSephy/es6-cheatsheet
- [Six nifty ES6 tricks](http://www.2ality.com/2016/05/six-nifty-es6-tricks.html)
- [First steps with ECMAScript 6](http://exploringjs.com/es6/ch_first-steps.html)
- https://www.sitepoint.com/lodash-features-replace-es6/
- [ES6 for humans](https://github.com/metagrover/ES6-for-humans)
- [ES6 Overview in 350 Bullet Points](https://ponyfoo.com/articles/es6)
- http://stack.formidable.com/es6-interactive-guide/#/
- https://jsfeatures.in/ES6
- http://es6-features.org

### Tagged Template Literals
- https://github.com/declandewet/common-tags
- http://mxstbr.blog/2016/11/styled-components-magic-explained/

### Modules
- [ECMAScript modules in browsers](https://jakearchibald.com/2017/es-modules-in-browsers/)

### Performance
- [The cost of transpiling es2015 in 2016](https://github.com/samccone/The-cost-of-transpiling-es2015-in-2016)
- [Performance of ES6 features relative to the ES5 baseline operations per second.](https://kpdecker.github.io/six-speed/)

### Videos
- [ES2015 & Beyond with Jay Phelps at Modern Web UI](https://www.youtube.com/watch?v=6P7hwhvlwig&list=WL&index=5)
- [Essential ES6 / ES2015 JavaScript](https://www.youtube.com/watch?v=CozSF5abcTA)

## Status, process, and documents for ECMA262
- https://github.com/tc39/ecma262

## Iteration
### [for...in](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in)
iterates over the property names

The for...in statement iterates over all enumerable properties of an object that are keyed by strings (ignoring ones keyed by Symbols), including inherited enumerable properties.

### [for...of](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of)
The for...of statement creates a loop iterating over iterable objects, including: built-in String, Array, array-like objects (e.g., arguments or NodeList), TypedArray, Map, Set, and user-defined iterables. It invokes a custom iteration hook with statements to be executed for the value of each distinct property of the object.

### [for statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for)
The for statement creates a loop that consists of three optional expressions, enclosed in parentheses and separated by semicolons, followed by a statement (usually a block statement) to be executed in the loop.

### [Array.prototype.forEach()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)

## Promises
- [HTML5 Rocks article](http://www.html5rocks.com/en/tutorials/es6/promises/)
- [Promise-based functions should not throw exceptions](http://www.2ality.com/2016/03/promise-rejections-vs-exceptions.html)
- [Tracking unhandled rejected Promises](http://www.2ality.com/2016/04/unhandled-rejections.html)
- [We have a problem with promises](https://pouchdb.com/2015/05/18/we-have-a-problem-with-promises.html)
- [MDN docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- https://github.com/sindresorhus/promise-fun
- https://bevacqua.github.io/promisees/

## Template Literals
- https://github.com/declandewet/common-tags

## Types
### instanceof
`value instanceof Constructor` is the same as `Constructor.prototype.isPrototypeOf(value)` and both check the Prototype-chain of value for occurrences of a specific object.

### typeof
`typeof(value) === 'something'`

### Reference
- [Check if a value is an object in JavaScript](http://stackoverflow.com/questions/8511281/check-if-a-value-is-an-object-in-javascript)
- [Why is 4 not an instance of Number?](http://stackoverflow.com/questions/472418/why-is-4-not-an-instance-of-number)

## Convert Base64 to byte array
- https://github.com/beatgammit/base64-js
- http://blog.danguer.com/2011/10/24/base64-binary-decoding-in-javascript/
- https://gist.github.com/borismus/1032746
- http://stackoverflow.com/questions/21797299/convert-base64-string-to-arraybuffer
- http://stackoverflow.com/questions/16245767/creating-a-blob-from-a-base64-string-in-javascript
- `Uint8Array.from(atob(base64_string), c => c.charCodeAt(0))`
  - https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/TypedArray/from

## Binary data
- ArrayBuffer / [Typed arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Typed_arrays)
  - [Typed Arrays: Binary Data in the Browser](https://www.html5rocks.com/en/tutorials/webgl/typed_arrays/)
- [Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob)
- [What is the difference between an ArrayBuffer and a Blob?](http://stackoverflow.com/questions/11821096/what-is-the-difference-between-an-arraybuffer-and-a-blob)
- [Sending and Receiving Binary Data](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Sending_and_Receiving_Binary_Data)
- http://stackoverflow.com/questions/13950865/javascript-render-png-stored-as-uint8array-onto-canvas-element-without-data-uri
- [Base64 Encoding & Performance, Part 1: What’s Up with Base64?](https://csswizardry.com/2017/02/base64-encoding-and-performance/)
- [Bitwise operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators)
  - `&` (and) and `|` (or)
  - bitshift: `<<` and `>>`
- See also: [[Canvas]]

## Dates
### Create Date from a specific UTC time
```js
new Date(Date.UTC(year, month, day, hour, minute, second))
```

### JSON.parse with ability to restore ISO-8601 strings as `Date` objects`
```js
/**
 * JSON.parse with ability to restore ISO-8601 strings as `Date` objects`
 * reference: https://blog.mariusschulz.com/2016/04/28/deserializing-json-strings-as-javascript-date-objects
 */
const dateFormat = /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}.\d{3}Z$/;
function reviver(key, value) {
  if (typeof value === 'string' && dateFormat.test(value)) {
    return new Date(value);
  }

  return value;
}
export function parseJSON(str) {
  return JSON.parse(str, reviver);
}
```
- [How do you create a JavaScript Date object with a set timezone without using a string representation](http://stackoverflow.com/questions/439630/how-do-you-create-a-javascript-date-object-with-a-set-timezone-without-using-a-s)
- [Date - JavaScript MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)

### Libraries
- https://github.com/date-fns/date-fns
- http://momentjs.com/
- https://github.com/taylorhakes/fecha

## Data Structures
- [Data Structures in JavaScript](http://blog.benoitvallon.com/category/data-structures-in-javascript/)

## Decorators
- https://github.com/wycats/javascript-decorators
- https://github.com/jayphelps/core-decorators.js
- http://raganwald.com/2015/06/26/decorators-in-es7.html
- https://phabricator.babeljs.io/T2645

## Color
Random
```js
'#'+Math.floor(Math.random()*16777215).toString(16);
```
- [Please.js](http://www.checkman.io/please/)
- [COLOURlovers](http://www.colourlovers.com/palettes)
- http://mediatemple.net/blog/tips/building-concentric-circles-with-nice-color-palettes-for-fun-and-science/

## Reference
- https://github.com/hemanth/functional-programming-jargon
- https://davidwalsh.name/essential-javascript-functions
- [AlgorithmVisualizer](http://jasonpark.me/AlgorithmVisualizer/)

## Related
- [[Ecmascript Examples]]