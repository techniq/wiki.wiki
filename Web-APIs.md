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
- https://github.com/mjackson/http-client - Compose HTTP clients using JavaScript's fetch API
- https://hacks.mozilla.org/2015/03/this-api-is-so-fetching/
- Reference
  - [Specification](https://fetch.spec.whatwg.org/)
  - https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
  - https://developer.mozilla.org/en-US/docs/Web/API/Response

### Content-Type
- http://stackoverflow.com/questions/4007969/application-x-www-form-urlencoded-or-multipart-form-data
- http://stackoverflow.com/questions/26723467/what-is-the-difference-between-form-data-x-www-form-urlencoded-and-raw-in-the-p
- https://gist.github.com/joyrexus/524c7e811e4abf9afe56
  - Includes curl examples
- https://fetch.spec.whatwg.org/#body-mixin
  - https://github.com/github/fetch/issues/263#issuecomment-209548790

## URLSearchParams
- [Easy URL manipulation with URLSearchParams](https://developers.google.com/web/updates/2016/01/urlsearchparams)
- [Polyfill](https://github.com/WebReflection/url-search-params)

## Performance timings
### Navigation Timing - `window.performance.timing`
- [Measuring Page Load Speed with Navigation Timing](http://www.html5rocks.com/en/tutorials/webperformance/basics/)
- [caniuse](http://caniuse.com/#feat=nav-timing) - IE9+

### Resource Timing - `window.performance.getEntries() / getEntriesByName(name)`
- [Measuring network performance with Resource Timing API](https://developers.googleblog.com/2013/12/measuring-network-performance-with.html)
- [caniuse](http://caniuse.com/#feat=resource-timing) - IE10+, No Safari

### User Timing - `window.performance.mark(...) / measure() `
- [User Timing API](http://www.html5rocks.com/en/tutorials/webperformance/usertiming/)
- [caniuse](http://caniuse.com/#feat=user-timing) - IE10+, No Safari

### High Resolution Time - `window.performance.now()`
- More precise than `Date.now() - performance.timing.navigationStart`
- [caniuse](http://caniuse.com/#feat=high-resolution-time) - IE10+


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

    var initialValue = document.documentElement.scrollTop || document.body.scrollTop;
    var change = to - initialValue;

    var initialTime = window.performance.now ? window.performance.now() : Date.now() - window.performance.timing.navigationStart;
    duration = duration || 500;

    var animateScroll = function(currentTime) {
      var elapsedTime = currentTime - initialTime;
      if (elapsedTime > duration) {
          elapsedTime = duration;
      }

      var value = initialValue + (change * easeInOut(elapsedTime/duration, 2));
      move(Math.round(value));

      if ((currentTime - initialTime) < duration) {
          // Queue another animation frame
          requestAnimationFrame(animateScroll);
      } else {
          // Animation complete
          if (callback && typeof(callback) === 'function') {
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

## Reading a file 
Useful for AJAX file upload
```html
<input type="file" id="file" name="file"/>
```
```js
var file = document.getElementById('file').files[0];
var fileReader = new FileReader();
fileReader.onloadend = function(e){
  var data = e.target.result;
  // send your binary data or do anything else with it
}

fileReader.readAsArrayBuffer();
// fileReader.readAsDataURL();
// fileReader.readAsText();
// fileReader.readAsBinaryString(file); // deprecated
```

- [Reading files in JavaScript using the File APIs](http://www.html5rocks.com/en/tutorials/file/dndfiles/)
- https://developer.mozilla.org/en-US/docs/Web/API/FileReader
- http://www.html5rocks.com/en/features/file_access

## Base64 image data
Convert `<img>` to base64 url
```js
/**
 * Convert an image to a base64 url
 * @param  {String}   url
 * @param  {String}   [outputFormat=image/png]
 */
function convertImageToBase64(img, outputFormat) {
  var originalWidth = img.style.width;
  var originalHeight = img.style.height;
  
  img.style.width = "auto";
  img.style.height = "auto";
  img.crossOrigin = "Anonymous";
  
  var canvas = document.createElement("canvas");
  canvas.width = img.width;
  canvas.height = img.height;

  var ctx = canvas.getContext("2d");
  ctx.drawImage(img, 0, 0);

  img.style.width = originalWidth;
  img.style.height = originalHeight;
  
  // Get the data-URL formatted image
  // Firefox supports PNG and JPEG. You could check img.src to
  // guess the original format, but be aware the using "image/jpg"
  // will re-encode the image.
  var dataUrl = canvas.toDataURL(outputFormat);

  //return dataURL.replace(/^data:image\/(png|jpg);base64,/, "");
  return dataUrl;
}
```

Example usage
```html
<img src="http://i.imgur.com/qIuEEhU.jpg" id="sample">
<pre id="fromImg">
  [fromImg]
</pre>
```
```js
window.addEventListener('load', function() {
  try {
    var url = convertImageToBase64(document.querySelector('#sample'));
    document.querySelector('#fromImg').innerHTML = url;
  } catch(e) {
    document.querySelector('#fromImg').innerHTML = e;
  }
});
```

Convert image url to base64 url
```js
/**
 * Convert an image to a base64 url
 * @param  {String}   url         
 * @param  {Function} callback    
 * @param  {String}   [outputFormat=image/png]           
 */
function convertImageUrlToBase64(url, callback, outputFormat){
  var img = new Image();
  img.crossOrigin = 'anonymous';
  img.onload = function(){
    callback(convertImageToBase64(this, outputFormat));
  };
  img.src = url;
}
```
Example usage
```js
convertImageUrlToBase64('http://i.imgur.com/qIuEEhU.jpg', function(url) {
  document.querySelector('#fromUrl').innerHTML = url;
});
```

## Screenshot DOM
using [html2canvas](https://github.com/niklasvh/html2canvas)
```js
html2canvas(document.body).then(function(canvas) {
    document.body.appendChild(canvas);
});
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