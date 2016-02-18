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

## Convert object property/values to string
```js
var o = {a:1, b:2, c:3};
Object.keys(o).map(key => `${key}=${o[key]}`).join('&') # 'a=1&b=2&c=3'
```

## jQuery
- [You might not need jQuery](http://youmightnotneedjquery.com/)
- [You don't need jQuery](http://blog.garstasio.com/you-dont-need-jquery/)

## Easing functions
- http://codepen.io/techniq/pen/ZGBNqB