## Center a fixed position element
Center horizontally and vertically
```css
position: fixed;
width: 500px;
height: 200px;
top: 50%;
left: 50%;
margin-top: -100px; // Negative half of height.
margin-left: -250px; // Negative half of width.
```

Center horizontally and vertically (IE9+)
```css
position: fixed;
width: 500px;
height: 200px;
top: calc(50% - 100px);
left: calc(50% - 250px);
```

Center horizontally only (IE8+)
```css
position: fixed;
width: 500px;
height: 200px;
margin: 5% auto; // Will not center vertically and won't work in IE6/7.
left: 0;
right: 0;
```
- http://stackoverflow.com/questions/2005954/center-a-positionfixed-element
- http://codepen.io/shshaw/full/gEiDt

## Box Sizing
- https://css-tricks.com/box-sizing/

## Flexbox
- https://jakearchibald.com/2014/dont-use-flexbox-for-page-layout/
- [Solved by Flexbox](http://philipwalton.github.io/solved-by-flexbox/)
- [A complete guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Flexbox Dice](https://davidwalsh.name/flexbox-dice)
  - http://codepen.io/techniq/pen/doOeBz

## Resources
- [Browser style defaults](http://codepen.io/techniq/pen/aOJMZy)
- [Device metrics](https://design.google.com/devices/)
- [Specificity calculator](http://specificity.keegan.st/)
- [Learn CSS Layout](http://learnlayout.com/)
- [Don't overthink grids](https://css-tricks.com/dont-overthink-it-grids/)