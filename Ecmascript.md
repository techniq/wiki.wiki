## ES5
- [You might not need underscore](https://www.reindex.io/blog/you-might-not-need-underscore/)
- https://github.com/cht8687/You-Dont-Need-Lodash-Underscore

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

## Convert object property/values to query string
```js
var o = {a:1, b:2, c:3};
var s = Object.keys(o).map(key => `${key}=${o[key]}`).join('&') # 'a=1&b=2&c=3'
```

## Convert query string to object
```js
var s = 'a=1&b=2&c=3';
var o = s.split('&').reduce((results, i) => {
  var parts = i.split('=');
  results[parts[0]] = parts[1];
  return results },
{});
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

## jQuery
- [You might not need jQuery](http://youmightnotneedjquery.com/)
- [You don't need jQuery](http://blog.garstasio.com/you-dont-need-jquery/)

## Easing functions
- http://codepen.io/techniq/pen/ZGBNqB

## ES6 / ES2015
- [Learn ES2015](http://babeljs.io/docs/learn-es2015/) / [Features](https://github.com/lukehoban/es6features)
- [You might not need lodash/underscore](https://www.reindex.io/blog/you-might-not-need-underscore/)
- [Compatibility table](http://kangax.github.io/compat-table/es6/)

### First or default
Using Array destructuring
```js
let [foo] = ['one item array'];
// foo === 'one item array'
```

### Shallow copy/clone
```js
var original = new SomeClass(/*...*/);
var clone = Object.assign(Object.create(original), original);
```
- http://codepen.io/techniq/pen/qdZeZm