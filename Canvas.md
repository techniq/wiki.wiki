## Reference
- [2d Canvas](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D)
- [Pixel manipulation with canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Pixel_manipulation_with_canvas)
  - [ctx.putImageData](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/putImageData)
- [ImageData](https://developer.mozilla.org/en-US/docs/Web/API/ImageData)
- [HTML5 Canvas - The Basics](https://dev.opera.com/articles/html5-canvas-basics/)

## Images
- [Using images](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Using_images)
- [Image Smoothing](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/imageSmoothingEnabled)

## Articles
- [How can I draw an image from the HTML5 File API on Canvas?](http://stackoverflow.com/questions/6775767/how-can-i-draw-an-image-from-the-html5-file-api-on-canvas)
- [HTML5 Canvas Resize (Downscale) Image High Quality?](http://stackoverflow.com/questions/18922880/html5-canvas-resize-downscale-image-high-quality)
- [Retro, crisp pixel art in HTML 5 games](https://belenalbeza.com/retro-crisp-pixel-art-in-html-5-games/)
- http://phoboslab.org/log/2012/09/drawing-pixels-is-hard
- http://www.html5canvastutorials.com/
- [Faster Canvas Pixel Manipulation with Typed Arrays](https://hacks.mozilla.org/2011/12/faster-canvas-pixel-manipulation-with-typed-arrays/)
- https://codepo8.github.io/canvas-images-and-pixels/

### High DPI / Retina
- [High DPI Canvas](https://www.html5rocks.com/en/tutorials/canvas/hidpi/)

## Examples
### Save image of canvas
```js
canvas.toDataURL('image/png')
canvas.toDataURL('image/jpeg', quality)
```
- [reference](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Pixel_manipulation_with_canvas#Saving_images)
- https://stackoverflow.com/questions/12796513/html5-canvas-to-png-file
- https://stackoverflow.com/questions/11112321/how-to-save-canvas-as-png-image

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

### Draw image from pixel array
Pixel data is store as `[r1,g1,b1,a1,r2,g2,b2,a2,...]`
```js
const canvas = document.getElementById('canvas');
const ctx = canvas.getContext('2d');
var dataLength = 100 * 100 * 4;

var pixelData = new Uint8ClampedArray(dataLength);
for (var i = 0; i < dataLength; i += 4) {
  pixelData[i] = 0;     // red
  pixelData[i+1] = 128; // green
  pixelData[i+2] = 128; // blue
  pixelData[i+3] = 255; // alpha
}

var imgData = new ImageData(pixelData, 100, 100);

ctx.putImageData(imgData, 0, 0);
```
- [StackOverflow](https://stackoverflow.com/questions/15908179/draw-image-from-pixel-array-on-canvas-with-putimagedata)

### Invert image
```js
// Get the CanvasPixelArray from the given coordinates and dimensions.
var imgd = context.getImageData(x, y, width, height);
var pix = imgd.data;

// Loop over each pixel and invert the color.
for (var i = 0, n = pix.length; i < n; i += 4) {
    pix[i  ] = 255 - pix[i  ]; // red
    pix[i+1] = 255 - pix[i+1]; // green
    pix[i+2] = 255 - pix[i+2]; // blue
    // i+3 is alpha (the fourth element)
}

// Draw the ImageData at the given (x,y) coordinates.
context.putImageData(imgd, x, y);
```

### Outline transparent PNG
- [Sticker Effect on Transparent PNGs with HTML5 Canvas](http://artplustech.com/sticker-effect-on-transparent-pngs-with-html5-canvas/)
- [Draw border around nontransparent part of image on canvas](http://stackoverflow.com/questions/28207232/draw-border-around-nontransparent-part-of-image-on-canvas)
- [How to add stroke/outline to transparent PNG image in JavaScript canvas](http://stackoverflow.com/questions/24039599/how-to-add-stroke-outline-to-transparent-png-image-in-javascript-canvas)

### Create transparent images
- [How to create transparency in images with canvas](https://www.patrick-wied.at/blog/how-to-create-transparency-in-images-with-html5canvas)

### Stroke / outline text
```js
var can = document.getElementById('canvas1');
var ctx = can.getContext('2d');

ctx.fillStyle = 'gray';
ctx.fillRect(0,0,500,500);

function drawStroked(text, x, y) {
    ctx.font = "80px Sans-serif"
    ctx.strokeStyle = 'black';
    ctx.lineWidth = 8;
    ctx.strokeText(text, x, y);
    ctx.fillStyle = 'white';
    ctx.fillText(text, x, y);
}

drawStroked("37°", 50, 150);
```
- http://jsfiddle.net/vNWn6/

## Resize ImageData
```js
function scaleImageData(imageData, scale) {
    var scaled = ctx.createImageData(imageData.width * scale, imageData.height * scale);
    var subLine = ctx.createImageData(scale, 1).data
    for (var row = 0; row < imageData.height; row++) {
        for (var col = 0; col < imageData.width; col++) {
            var sourcePixel = imageData.data.subarray(
                (row * imageData.width + col) * 4,
                (row * imageData.width + col) * 4 + 4
            );
            for (var x = 0; x < scale; x++) subLine.set(sourcePixel, x*4)
            for (var y = 0; y < scale; y++) {
                var destRow = row * scale + y;
                var destCol = col * scale;
                scaled.data.set(subLine, (destRow * scaled.width + destCol) * 4)
            }
        }
    }

    return scaled;
}
```
- https://stackoverflow.com/questions/3448347/how-to-scale-an-imagedata-in-html-canvas

## Create a Paint Bucket Tool
- http://www.williammalone.com/articles/html5-canvas-javascript-paint-bucket-tool/
- https://github.com/katspaugh/canvas-bucket

## Apps
- http://www.piskelapp.com/
- http://pixieengine.com/pixel-editor

## Libraries
- http://konvajs.github.io/
- https://github.com/pixelass/to-pixels - convert images to pixel art
- https://github.com/nodeca/pica - Resize image in browser with high quality and high speed