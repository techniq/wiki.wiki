
## Center a fixed position element
Center horizontally and vertically
```scss
.fixed-center {
  position: fixed;
  width: 500px;
  height: 200px;
  top: 50%;
  left: 50%;
  margin-top: -100px;  // Negative half of height.
  margin-left: -250px; // Negative half of width.
}
```

Center horizontally and vertically (IE9+)
```css
.fixed-center {
  position: fixed;
  width: 500px;
  height: 200px;
  top: calc(50% - 100px);
  left: calc(50% - 250px);
}
```

Center horizontally only (IE8+)
```css
.fixed-horizontally {
  position: fixed;
  width: 500px;
  height: 200px;
  margin: 5% auto; // Will not center vertically and won't work in IE6/7.
  left: 0;
  right: 0;
}
```

Center horizontally and vertically using Flexbox container (IE10+ with prefixes)
```css
.fixed-center-container {
  display: flex;
  align-items: center;
  justify-content: center;
}
```
- http://stackoverflow.com/questions/2005954/center-a-positionfixed-element
- http://codepen.io/shshaw/full/gEiDt

## Full Width Containers in Limited Width Parents
```css
.full-width {
  width: 100vw;
  position: relative;
  left: 50%;
  right: 50%;
  margin-left: -50vw;
  margin-right: -50vw;
}
```
- More options: https://css-tricks.com/full-width-containers-limited-width-parents/

## Shapes
```css
.circle {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  background-color: #3498db;
}

.square {
  width: 100px;
  height: 100px;
  background-color: #c0392b;
}

.triangle {
  width: 0;
  height: 0;
  border-left:    50px solid transparent;
  border-right:   50px solid transparent;
  border-bottom: 100px solid #2ecc71;
}

.trapezoid {
  width: 100px;
  height: 0;
  border-left:    50px solid transparent;
  border-right:   50px solid transparent;
  border-bottom: 100px solid #9b59b6;
}

/* 3 triangles rotated into position */
.star {
  position: relative;
  width: 0px;
  height: 0px;
  border-left:  100px solid transparent;
  border-right: 100px solid transparent;
  border-bottom: 70px solid #f1c40f;
  transform: rotate(35deg);
  
  &:before {
    content: '';
    position: absolute;
    display: block;
    top: -45px;
    left: -65px;
    width: 0;
    height: 0;
    border-left:   30px solid transparent;
    border-right:  30px solid transparent;
    border-bottom: 80px solid #f1c40f;
    transform: rotate(-35deg);
  }
  &:after {
    content: '';
    position: absolute;
    display: block;
    top: 3px;
    left: -105px;
    width: 0px;
    height: 0px;
    border-left:  100px solid transparent;
    border-right: 100px solid transparent;
    border-bottom: 70px solid #f1c40f;
    transform: rotate(-70deg);
  }
}

.pie {
  position: relative;
  width: 100px;
  height: 100px;
  border: 3px solid #e67e22;
  border-radius: 50%;
  overflow: hidden;
  
  &:before {
    content: '';
    position: absolute;
    display: block;
    width: 50px;
    height: 50px;
    background-color: #e67e22;
    z-index: -1;
  }
}

figure {
  display: inline-block;
  line-height: 100px;
  text-align: center;
}
```

```html
<div class="container">
  <figure class="circle">Circle</figure>
  <figure class="square">Square</figure>
  <figure class="triangle">Triangle</figure>
  <figure class="trapezoid">Trapezoid </figure>
  <figure class="pie">pie</figure>
  <figure class="star">Star</figure>
</div>
```
- http://codepen.io/techniq/pen/fFisl

## Evenly distribute elements
- https://css-tricks.com/equidistant-objects-with-css/
- http://stackoverflow.com/questions/7245018/how-to-evenly-distribute-elements-in-a-div-next-to-each-other

## Checkerboard
### Using `linear-gradient`
```scss
$color1: #444;
$color2: #333;
$size: 50px; // or 50vw or 50vh

body {
    background-image:
      linear-gradient(45deg, $color1 25%, transparent 25%, transparent 75%, $color1 75%),
      linear-gradient(45deg, $color1 25%, $color2 25%, $color2 75%, $color1 75%);
  
    background-size: $size $size;
    
    background-position:
      0 0,
      $size/2 $size/2
}
```
- https://codepen.io/techniq/pen/XaRbNJ

### Using `nth-child()` if items wrap and are a known width
```css
div:nth-child(8n+1),
div:nth-child(8n+3),
div:nth-child(8n+6),
div:nth-child(8n) {
    background-color:black
}

div:nth-child(8n+2),
div:nth-child(8n+4),
div:nth-child(8n+5),
div:nth-child(8n+7) {
    background-color:gray
}
```
- https://stackoverflow.com/questions/23394734/css-nth-child-checkered

### Using `nth-child()` if items are groups by row
```css
tr:nth-child(odd) {
  background: rgba(0,0,255,0.5);
}

td:nth-child(even) {
  background: rgba(255,0,0,0.5);
}

tr:nth-child(odd) td:nth-child(even) {
  background: #fff;
}
```
- http://www.the-art-of-web.com/css/nth-child-selector/