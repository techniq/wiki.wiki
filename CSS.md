## Box Sizing
```css
*, *:before, *:after {
  box-sizing: border-box;
}
```
or
```css
html {
  box-sizing: border-box;
}
*, *:before, *:after {
  box-sizing: inherit;
}
```
- http://www.paulirish.com/2012/box-sizing-border-box-ftw/
- https://css-tricks.com/box-sizing/

## Flexbox
- https://jakearchibald.com/2014/dont-use-flexbox-for-page-layout/
- [Solved by Flexbox](http://philipwalton.github.io/solved-by-flexbox/)
- [A complete guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Flexbox Dice](https://davidwalsh.name/flexbox-dice)
  - http://codepen.io/techniq/pen/doOeBz
- [What the FlexBox?!](http://flexbox.io/#/) - 20 video tutorials
- http://wesbos.com/flexbox-resources/
- https://github.com/philipwalton/flexbugs
- [Flexbox playground](http://codepen.io/enxaneta/full/adLPwv/)

## Background properties
- [The Background Properties](https://bitsofco.de/the-background-properties/?utm_source=codropscollective)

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

## Comma-Separated Lists
Make list items look like a real, comma-separated list:
```css
ul > li:not(:last-child)::after {
  content: ",";
}
```
- https://github.com/AllThingsSmitty/css-protips#comma-separated-lists

## Use Attribute Selectors with Empty Links
Display links when the <a> element has no text value but the href attribute has a link:
```css
a[href^="http"]:empty::before {
  content: attr(href);
}
```

## Change case of content
```css
.uppercase {
  text-transform: uppercase;
}

.lowercase {
  text-transform: lowercase;
}

.capitalize {
  text-transform: capitalize;
}
```

## Spinners
- http://tobiasahlin.com/spinkit/
- http://codepen.io/collection/HtAne/

## Design ideas
- http://tympanus.net/Development/CreativeButtons/
- http://tympanus.net/Development/IconHoverEffects/

## Animations
- https://github.com/sparkbox/bouncy-ball - Kind of like TodoMVC, but for web animation

## Bootstrap
- http://getbootstrap.com/
- http://fezvrasta.github.io/bootstrap-material-design/bootstrap-elements.html

## Transforms
- http://franklinta.com/2014/09/08/computing-css-matrix3d-transforms/
- https://dev.opera.com/articles/understanding-the-css-transforms-matrix/
- http://www.useragentman.com/matrix/#

## Modules
- Webpack
  - https://github.com/webpack/css-loader
    - https://github.com/gajus/react-css-modules
- JSPM
  - https://github.com/geelen/jspm-loader-css
  - https://github.com/geelen/jspm-loader-css-modules
- Babel
  - https://github.com/michalkvasnicak/babel-plugin-css-modules-transform
    - https://github.com/css-modules/css-modules-require-hook
- [react-pacomo](https://github.com/unicorn-standard/react-pacomo) - transform component `className` props without a build step

## Resources
- [Browser style defaults](http://codepen.io/techniq/pen/aOJMZy)
- [Device metrics](https://design.google.com/devices/)
- [Specificity calculator](http://specificity.keegan.st/)
- [Learn CSS Layout](http://learnlayout.com/)
- [Don't overthink grids](https://css-tricks.com/dont-overthink-it-grids/)
- https://github.com/AllThingsSmitty/css-protips
- http://alistapart.com/article/axiomatic-css-and-lobotomized-owls
- http://desandro.github.io/3dtransforms/docs/introduction.html
- https://fortawesome.github.io/Font-Awesome/icons/
- https://www.google.com/design/spec/style/color.html