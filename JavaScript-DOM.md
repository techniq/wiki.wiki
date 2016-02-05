## Parse JSON body (without [JSON Formatter](https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa?utm_source=chrome-ntp-icon) extension)
```js
JSON.parse(document.body.innerText)
```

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

## Performance
- [CSS Triggers](http://csstriggers.com/)
- [How (not) to trigger a layout in WebKit](http://gent.ilcore.com/2011/03/how-not-to-trigger-layout-in-webkit.html)
- [Prevent Layout Thrashing](http://wilsonpage.co.uk/preventing-layout-thrashing/)
  - [fastdom](https://github.com/wilsonpage/fastdom)
- [Rendering Performance](https://developers.google.com/web/fundamentals/performance/rendering/)
- [High Performance Animations](http://www.html5rocks.com/en/tutorials/speed/high-performance-animations/)
- [Runtime performance checklist](http://calendar.perfplanet.com/2013/the-runtime-performance-checklist/)
- [FLIP your animations](https://aerotwist.com/blog/flip-your-animations/)