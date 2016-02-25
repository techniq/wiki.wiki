## Parse JSON body
```js
JSON.parse(document.body.innerText)
```
- [JSON Formatter](https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa?utm_source=chrome-ntp-icon) Chrome extension

## Async
### Promises
- http://www.html5rocks.com/en/tutorials/es6/promises/
- https://davidwalsh.name/promises

### async / await
- https://jakearchibald.com/2014/es7-async-functions/

## Fetch
- https://developers.google.com/web/updates/2015/03/introduction-to-fetch?hl=en
- https://jakearchibald.com/2015/thats-so-fetch/
- https://davidwalsh.name/fetch
- [polyfill](https://github.com/github/fetch)
- [Browser support](http://caniuse.com/#feat=fetch)

## URLSearchParams
- [Easy URL manipulation with URLSearchParams](https://developers.google.com/web/updates/2016/01/urlsearchparams)
- [Polyfill](https://github.com/WebReflection/url-search-params)

## window.requestAnimationFrame polyfill
```js
// requestAnimationFrame polyfill
// http://paulirish.com/2011/requestanimationframe-for-smart-animating/
// http://my.opera.com/emoller/blog/2011/12/20/requestanimationframe-for-smart-er-animating
(function() {
    var lastTime = 0;
    var vendors = ['ms', 'moz', 'webkit', 'o'];
    for(var x = 0; x < vendors.length && !window.requestAnimationFrame; ++x) {
        window.requestAnimationFrame = window[vendors[x]+'RequestAnimationFrame'];
        window.cancelAnimationFrame =  window[vendors[x]+'CancelAnimationFrame'] || window[vendors[x]+'CancelRequestAnimationFrame'];
    }

    if (!window.requestAnimationFrame)
        window.requestAnimationFrame = function(callback, element) {
            var currentTime = Date.now() - window.performance.timing.navigationStart;
            var timeToCall = Math.max(0, 16 - (currentTime - lastTime));
            var id = window.setTimeout(function() { callback(currentTime + timeToCall); }, timeToCall);
            lastTime = currentTime + timeToCall;
            return id;
        };

    if (!window.cancelAnimationFrame)
        window.cancelAnimationFrame = function(id) {
            clearTimeout(id);
        };
}());
```

## Smooth scroll
Some easing methods to make the transition non-linear
```js
function easeIn(t, pow) {
  return Math.pow(t, pow);
}
function easeOut(t, pow) {
  return 1 - easeIn(1-t, pow);
}

function easeInOut(t, pow) {
  if (t < 0.5) {
    return easeIn(t * 2, pow) / 2;
  } else {
    return 1 - easeIn((1-t) * 2, pow) / 2;
  }
}
```

Scroll `to` a specific offset over the requested `duration`
```js
function scrollTo(to, duration, callback) {
    // Firefox and IE use `document.documentElement.scrollTop` (documentElement == <html>)
    // while Chrome still uses `document.body.scrollTop`
    function move(amount) {
        document.documentElement.scrollTop = amount; // Firefox/IE
        document.body.scrollTop = amount;            // Chrome
    }

    var initialValue = document.documentElement.scrollTop || document.body.scrollTop;;
    var change = to - initialValue;

    var initialTime = window.performance.now ? window.performance.now() : Date.now() - window.performance.timing.navigationStart;
    duration = duration || 500;

    var values = [];
    var animateScroll = function(currentTime) {
      var elapsedTime = currentTime - initialTime;
      if (elapsedTime > duration) {
          elapsedTime = duration;
      }

      var value = initialValue + (change * easeInOut(elapsedTime/duration, 2));
      values.push({elapsedTime: elapsedTime, value: Math.round(value)});
      move(Math.round(value));

      if ((currentTime - initialTime) < duration) {
          // Queue another animation frame
          requestAnimationFrame(animateScroll);
      } else {
          // Animation complete
          if (callback && typeof(callback) === 'function') {
            // console.table(values);
            callback();
        }
      }
    };
    animateScroll(initialTime);
}
```

Scroll to a element
```js
function scrollToSelector(element) {
    return function() {
        var elementTop = element.getBoundingClientRect().top;

        // IE9 doesn't appear to support `window.scrollY`, but does support `window.pageYOffset`
        var scrollAmount = elementTop + window.pageYOffset;
        var startTime = new Date();
        scrollTo(scrollAmount, 500);
    };
}

scrollToSelector(document.querySelector('#foo'));
scrollToSelector(document.querySelector('section.about'));
```

## Bluetooth
- https://developers.google.com/web/updates/2015/07/interact-with-ble-devices-on-the-web
- https://elements.polymer-project.org/elements/platinum-bluetooth
- https://blog.polymer-project.org/announcements/2015/09/10/discover-and-communicate-with-nearby-bluetooth-devices/

## Current executing script
`document.currentScript` or [polyfill](https://github.com/JamesMGreene/document.currentScript)
- See also: https://gist.github.com/cphoover/6228063 and http://stackoverflow.com/questions/984510/what-is-my-script-src-url

## Browser support
- http://caniuse.com/
- [Chrome Platform Status](https://www.chromestatus.com/features)
- [IE Platform Status](https://dev.windows.com/en-us/microsoft-edge/platform/status/)
- [Browser support](https://docs.google.com/spreadsheets/d/12LveM95oJRwJE2qSVBEzy-8XEucFZGZt6JUqEioq50c/edit#gid=1)
- [Internet Explorer Windows Compatibility](https://en.wikipedia.org/wiki/Internet_Explorer_versions#Windows)

## Reference
- https://developer.mozilla.org/en-US/docs/Web/API


Blogs
- https://jakearchibald.com/
- https://davidwalsh.name/
- https://aerotwist.com/

Other
- https://davidwalsh.name/essential-javascript-functions