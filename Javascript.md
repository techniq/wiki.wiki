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