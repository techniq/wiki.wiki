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

### Performance
  - [The cost of transpiling es2015 in 2016](https://github.com/samccone/The-cost-of-transpiling-es2015-in-2016)
  - [Performance of ES6 features relative to the ES5 baseline operations per second.](https://kpdecker.github.io/six-speed/)

### Videos
- [ES2015 & Beyond with Jay Phelps at Modern Web UI](https://www.youtube.com/watch?v=6P7hwhvlwig&list=WL&index=5)
- [Essential ES6 / ES2015 JavaScript](https://www.youtube.com/watch?v=CozSF5abcTA)

## Status, process, and documents for ECMA262
- https://github.com/tc39/ecma262

## Promises
- [HTML5 Rocks article](http://www.html5rocks.com/en/tutorials/es6/promises/)
- [Promise-based functions should not throw exceptions](http://www.2ality.com/2016/03/promise-rejections-vs-exceptions.html)
- [Tracking unhandled rejected Promises](http://www.2ality.com/2016/04/unhandled-rejections.html)
- [We have a problem with promises](https://pouchdb.com/2015/05/18/we-have-a-problem-with-promises.html)
- [MDN docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

## Template Literals
- https://github.com/declandewet/common-tags

## Convert object to query string
```js
var o = {a:1, b:2, c:3};
var s = Object.keys(o).map(key => `${key}=${o[key]}`).join('&') // 'a=1&b=2&c=3'
```

## Convert query string to object
```js
var s = 'a=1&b=2&c=3';
var o = s.split('&').reduce((results, i) => {
  var parts = i.split('=');
  results[parts[0]] = parts[1];
  return results
}, {});
```

## Get query string parameter
```js
function getParameterByName(name, url) {
    if (!url) url = window.location.href;
    name = name.replace(/[\[\]]/g, "\\$&");
    var regex = new RegExp("[?&]" + name + "(=([^&#]*)|&|#|$)"),
        results = regex.exec(url);
    if (!results) return null;
    if (!results[2]) return '';
    return decodeURIComponent(results[2].replace(/\+/g, " "));
}
```
- http://stackoverflow.com/questions/901115/how-can-i-get-query-string-values-in-javascript


## Get current user unescaped and copy to copy buffer (Chrome)
```js
copy(unescape(window.location.href))
```

## Convert JSON boolean strings ("true"/"false") to boolean values

### Convert `undefined` to `false`
```js
JSON.parse(someVariable || false)
```

Returns
  - `"true"` => `true`
  - `"false"` => `false`
  - `undefined` => `false`

---

### Retain `undefined` as `undefined`
```js
someVariable && JSON.parse(someVariable)
```

Returns
  - `"true"` => `true`
  - `"false"` => `false`
  - `undefined` => `undefined`

## Easing functions
- http://codepen.io/techniq/pen/ZGBNqB

## First or undefined
```js
var array = ['one item array'];
var foo = array && array[0];
```
or using ES6 array destructuring
```js
let [foo] = ['one item array'];
// foo === 'one item array'
```

## Destructuring
Array
```js
let [first_name, last_name] = 'Sean Lynch'.split(' ')
```
Object
```js
var {one, two} = {one: 1, two: 2}
```


## Group by
```js
function groupBy(arr, propName) {
  return arr.reduce((results, i) => {
    if (i[propName] in results) {
      results[i[propName]].push(i);
    } else {
      results[i[propName]] = [i];
    }
    return results;
  }, {});
}
```

## Sort array of objects by property
```js
arr.sort((a,b) => (a.prop > b.prop) ? 1 : (a.prop < b.prop ) ? -1 : 0); 
```
- http://stackoverflow.com/questions/1129216/sort-array-of-objects-by-string-property-value-in-javascript

## Shallow copy/clone
```js
var original = new SomeClass(/*...*/);
var clone = Object.assign(Object.create(original), original);
```
- http://codepen.io/techniq/pen/qdZeZm

## Remove object from array based on property value
```js
var removeIndex = arr.map(i => i.someProp).indexOf(valueOfPropToRemove);
if (removeIndex > -1) {
  let objectRemoved = arr.splice(removeIndex, 1);
}
```
- http://stackoverflow.com/a/26327271/191902

## Range
```js
[...Array(5).keys()]
// or
Array.from(new Array(20), (x,i) => i + LOWER_BOUND)
```
- [Reference](http://stackoverflow.com/questions/3895478/does-javascript-have-a-method-like-range-to-generate-an-array-based-on-suppl)

## Get object properties
```js
for (var property in object) {
  if (object.hasOwnProperty(property)) {
    ...
  }
}
```
or
```js
Object.keys(obj).forEach((key,index) => ...)
```
- http://stackoverflow.com/questions/8312459/iterate-through-object-properties
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in

## Types
- [Check if a value is an object in JavaScript](http://stackoverflow.com/questions/8511281/check-if-a-value-is-an-object-in-javascript)

## Convert string to number
```js
Number(x);
parseInt(x, 10);
parseFloat(x);
+x;
```
- http://stackoverflow.com/questions/12862624/whats-the-fastest-way-to-convert-string-to-number-in-javascript

## Convert Base64 to byte array
- https://github.com/beatgammit/base64-js
- http://blog.danguer.com/2011/10/24/base64-binary-decoding-in-javascript/
- https://gist.github.com/borismus/1032746
- http://stackoverflow.com/questions/21797299/convert-base64-string-to-arraybuffer
- http://stackoverflow.com/questions/16245767/creating-a-blob-from-a-base64-string-in-javascript
- `Uint8Array.from(atob(base64_string), c => c.charCodeAt(0))`
  - https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/TypedArray/from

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

## Dates
Libraries
- http://momentjs.com/
- https://github.com/taylorhakes/fecha

## Data Structures
- [Data Structures in JavaScript](http://blog.benoitvallon.com/category/data-structures-in-javascript/)

## Reference
- https://github.com/hemanth/functional-programming-jargon
- [AlgorithmVisualizer](http://jasonpark.me/AlgorithmVisualizer/)