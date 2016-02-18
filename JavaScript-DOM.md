## Parse JSON body (without [JSON Formatter](https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa?utm_source=chrome-ntp-icon) extension)
```js
JSON.parse(document.body.innerText)
```

## Convert NodesList to Array
`document.querySelectorAll()` returns an instance of NodeList, which do not include methods from Array like `forEach`, `map`, and `filter`.  You can convert a NodeList to an array using one of the following:

```js
var divs = document.querySelectorAll('div');

var nodeArray = Array.prototype.slice.call(divs);
var nodeArray = [].slice.call(divs);
var nodeArray = Array.from(divs); // Modern browsers
```
- https://davidwalsh.name/nodelist-array

The [DOM standard](https://dom.spec.whatwg.org/) has added `.query` and `.queryAll` which returns an instead of the new `Elements` class which extends Array.  Until browser support is added, [barberboy/dom-elements](https://github.com/barberboy/dom-elements) polyfill can be used.

## Iterate DOM prototype chain
```js
var elementName = 'div'; // 'a', 'p', etc
var namespace = 'html' // or 'svg';

var element = document.createElementNS(namespace.value, elementName.value);
var proto = Object.getPrototypeOf(element);
var prototypeProperties = [];
do {
  prototypeProperties.push({
    name: proto.constructor.name,
    properties: Object.getOwnPropertyNames(proto)
  });
}
while (proto = Object.getPrototypeOf(proto));

for (var prototypeProperty of prototypeProperties) {
  console.log(prototypeProperty.name);
  prototypeProperty.properties.forEach(propertyName => console.log('  - ' + propertyName));
}
```
- http://codepen.io/techniq/pen/zGBNOy

## Find all elements with a specific style attribute
```js
// Array.from polyfill
if (!Array.from) {
    Array.from = function (object) {
        'use strict';
        return [].slice.call(object);
    };
}

function getRuleSelectorsWithStyle(styleName) {
  return Array.from(document.styleSheets).reduce(function(results, styleSheet) { 
    if (styleSheet.rules) {
      var rules = Array.from(styleSheet.rules); 

      rules.forEach(function(rule) {
        if (rule.type === CSSRule.STYLE_RULE) {
          var styleDeclarations = Array.from(rule.style);

          styleDeclarations.forEach(function(styleDeclaration) {
            if (new RegExp(styleName).test(styleDeclaration)) {
              if (!(rule.selectorText in results)) {
                // Only add rule once for each selector for (ex. border-.*-radius => border-top-left-radius, border-top-right-radius, etc) 
                results.push(rule.selectorText);
              }
            }
          });
        }
      })
    }

    return results;
  }, []);
}

function getElementsWithStyle(styleName) {
  return getRuleSelectorsWithStyle(styleName).reduce(function(results, ruleSelector) {
    var elements = Array.from(document.querySelectorAll(ruleSelector));
    if (elements.length) {
      results[ruleSelector] = elements;
    }
    return results;
  }, {});
}

function getElementsWithStyle(styleName) {
  return Array.from(document.styleSheets).reduce(function(results, styleSheet) { 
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
getRuleSelectorsWithStyle('border.*radius');
getRuleSelectorsWithStyle('box-shadow');

getElementsWithStyle('border.*radius');
getElementsWithStyle('box-shadow');
```

## Events

### Preventing default
Older versions of IE (<=8) do not set `e` on event handlers (must use global `event` object) or provide a `.preventDefault()` function.
```js
el.onclick = function(e) {
  event.preventDefault ? event.preventDefault() : event.returnValue = false;
  ...
}
```
- http://stackoverflow.com/questions/1000597/event-preventdefault-function-not-working-in-ie

### Listening to events
```js
el.onclick = someFunc;
// or
if (el.addEventListener) {
  el.addEventListener('click', someFunc, false); 
} else if (el.attachEvent)  {
  el.attachEvent('onclick', someFunc);
}
```
- https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener

## Web Components
- https://github.com/mateusortiz/webcomponents-the-right-way

## Performance
- [CSS Triggers](http://csstriggers.com/)
- [How (not) to trigger a layout in WebKit](http://gent.ilcore.com/2011/03/how-not-to-trigger-layout-in-webkit.html)
- [Prevent Layout Thrashing](http://wilsonpage.co.uk/preventing-layout-thrashing/)
  - [fastdom](https://github.com/wilsonpage/fastdom)
- [Rendering Performance](https://developers.google.com/web/fundamentals/performance/rendering/)
- [High Performance Animations](http://www.html5rocks.com/en/tutorials/speed/high-performance-animations/)
- [Runtime performance checklist](http://calendar.perfplanet.com/2013/the-runtime-performance-checklist/)
- [FLIP your animations](https://aerotwist.com/blog/flip-your-animations/)
- http://www.perf-tooling.today/

## Reference
- [You might not need jQuery](http://youmightnotneedjquery.com/)
- [Some jQuery Functions And Their JavaScript Equivalents](http://callmenick.com/post/jquery-functions-javascript-equivalents)
- http://caniuse.com/
- [Browser support](https://docs.google.com/spreadsheets/d/12LveM95oJRwJE2qSVBEzy-8XEucFZGZt6JUqEioq50c/edit#gid=1)
- [Polyfills](https://github.com/Modernizr/Modernizr/wiki/HTML5-Cross-Browser-Polyfills)
- [The all-in-one almost-alphabetical guide to detecting everything](http://diveintohtml5.info/everything.html)
- http://diveintohtml5.info/index.html

