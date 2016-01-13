## Find all elements with a specific style attribute
```js
// Array.from polyfill
if (!Array.from) {
    Array.from = function (object) {
        'use strict';
        return [].slice.call(object);
    };
}

var styleSheets = Array.from(document.styleSheets);

function getElementsWithStyle(styleName) {
  return styleSheets.reduce(function(results, styleSheet) { 
    if (styleSheet.rules) {
      var rules = Array.from(styleSheet.rules); 

      rules.forEach(function(rule) {
        if (rule.type === CSSRule.STYLE_RULE) {
          var styleDeclarations = Array.from(rule.style);

          styleDeclarations.forEach(function(styleDeclaration) {
            if (new RegExp(styleName).test(styleDeclaration)) {
              if (!(rule.selectorText in results)) {
                // Only add rule once for each selector for (ex. border-.*-radius => border-top-left-radius, border-top-right-radius, etc) 
                results[rule.selectorText] = Array.from(document.querySelectorAll(rule.selectorText))
              }
            }
          });
        }
      })
    }

    return results;
  }, {});
}
```
```js
getElementsWithStyle('border.*radius');
getElementsWithStyle('box-shadow');
```

---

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