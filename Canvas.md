## Reference
- [2d Canvas](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)
- [Pixel manipulation with canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Pixel_manipulation_with_canvas)
- [How can I draw an image from the HTML5 File API on Canvas?](http://stackoverflow.com/questions/6775767/how-can-i-draw-an-image-from-the-html5-file-api-on-canvas)

## Examples
### Draw image from File Input

#### Using [URL.createObjectURL](https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL)
```js
var input = document.getElementById('input');
input.addEventListener('change', handleFiles);

function handleFiles(e) {
    var ctx = document.getElementById('canvas').getContext('2d');
    var img = new Image;
    img.src = URL.createObjectURL(e.target.files[0]);
    img.onload = function() {
        ctx.drawImage(img, 20,20);
        alert('the image is drawn');
    }
}
```
http://jsfiddle.net/t7mv6/86/

#### Using [FileReader](https://developer.mozilla.org/en-US/docs/Web/API/FileReader)
```js
var input = document.getElementById('input');
input.addEventListener('change', handleFiles);

function handleFiles(e) {
    var ctx = document.getElementById('canvas').getContext('2d');
    var reader = new FileReader;
    reader.onload = function(event) {
        var img = new Image;
        img.src = event.target.result;
        img.onload = function() {
            ctx.drawImage(img, 20,20);
            alert('the image is drawn');
        }
    }
    reader.readAsDataURL(e.target.files[0]);
}
```
- http://jsfiddle.net/t7mv6/

#### Other
- http://codepen.io/techniq/pen/mRWJWe
- [StackOverflow](http://stackoverflow.com/questions/6775767/how-can-i-draw-an-image-from-the-html5-file-api-on-canvas)

## Libraries
- http://konvajs.github.io/