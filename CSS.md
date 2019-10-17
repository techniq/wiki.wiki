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

## Background
- [The Background Properties](https://bitsofco.de/the-background-properties/?utm_source=codropscollective)
- [Use Cases for Fixed Backgrounds in CSS](https://css-tricks.com/use-cases-fixed-backgrounds-css/)

## Masking / Clipping
- [CSS Masking](https://www.html5rocks.com/en/tutorials/masking/adobe/)
- `clip: rect(10px, 290px, 190px, 10px);`
  - only supports rectangular clipping
  - element must also be `position: absolute;`
  - deprecated: use `clip-path`
  - [mdn](https://developer.mozilla.org/en-US/docs/Web/CSS/clip)
- `clip-path: url(#clipping);`
  - References `<clipPath id="clipping">...</clipPath>` in SVG or basic shapes like `insert`, `circle`, `ellipse`, and `polygon`
  - can be animated
  - [mdn](https://developer.mozilla.org/en-US/docs/Web/CSS/clip-path)
  - [caniuse](https://caniuse.com/#feat=css-clip-path)
- `mask`
  - [caniuse](https://caniuse.com/#feat=css-masks)
- `mask-image`
- `mask-border`

## Table
- [CSS-Tricks table-layout](https://css-tricks.com/almanac/properties/t/table-layout/)
- [MDN table-layout](https://developer.mozilla.org/en-US/docs/Web/CSS/table-layout)
- [Fixed Table Layouts](https://css-tricks.com/fixing-tables-long-strings/)

## Flexbox
- https://jakearchibald.com/2014/dont-use-flexbox-for-page-layout/
- [Solved by Flexbox](http://philipwalton.github.io/solved-by-flexbox/)
- [A complete guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Flexbox Dice](https://davidwalsh.name/flexbox-dice)
  - http://codepen.io/techniq/pen/doOeBz
- http://flexboxfroggy.com/
- [What the FlexBox?!](http://flexbox.io/#/) - 20 video tutorials
- http://wesbos.com/flexbox-resources/
- https://github.com/philipwalton/flexbugs
- [Flexbox playground](http://codepen.io/enxaneta/full/adLPwv/)
- https://railslove.github.io/react-flexbox-playground/
- [How Flexbox works — explained with big, colorful, animated gifs](https://medium.freecodecamp.com/an-animated-guide-to-flexbox-d280cf6afc35#.a8ch52uqu)
- http://yoksel.github.io/flex-cheatsheet/
- http://flexboxzombies.com/p/flexbox-zombies
- http://vudav.github.io/flexbox-cheatsheet/
- [Flexbox: space-between, Flexbox's Unsung Hero](https://codepen.io/noahblon/post/a-practical-guide-to-flexbox-understanding-space-between-the-unsung-hero)
- [The Difference Between Width and Flex Basis](https://gedd.ski/post/the-difference-between-width-and-flex-basis/)
- [Flex Layout Editor](http://www.csstutorial.org/flex-both.html)

## Grid

- [New things CSS grid brings to the </table>](https://medium.com/@js_tut/new-things-css-grid-brings-to-the-table-e465cb5d2841)
- [CSS Grid – Table layout is back. Be there and be square.](https://developers.google.com/web/updates/2017/01/css-grid)
- [A Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- http://cssgridgarden.com/
- https://fettblog.eu/grid-concepts/
- https://gridbyexample.com/
- [Things I’ve Learned About CSS Grid Layout](https://css-tricks.com/things-ive-learned-css-grid-layout/)
- [Responsive data tables with CSS Grid](https://medium.com/evodeck/responsive-data-tables-with-css-grid-3c58ecf04723)
- [Using CSS Grid the right way](https://vgpena.github.io/using-css-grid-the-right-way/)
- [CSS Grid Generator](https://cssgrid-generator.netlify.com/)

### Level 2 (subgrid)
- [CSS Grid Level 2: Here Comes Subgrid](https://www.smashingmagazine.com/2018/07/css-grid-2/)

### Videos
- [CSS Grid Tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9itC4TxYMzFCfveyutyPOCY)
- [Basics of CSS Grid: The Big Picture](https://www.youtube.com/watch?v=FEnRpy9Xfes)

### Examples
- [Grid with hscroll](https://codepen.io/bludev/pen/BmpwPP)
- [React Grid + React Measure](https://codesandbox.io/s/xp4nk64qxq)
- [Building a Scrapbook Layout with CSS Grid](https://css-irl.info/building-a-scrapbook-layout-with-css-grid/)

## `display: contents`
useful with Grid and Flexbox
- [More accessible markup with display: contents](https://hiddedevries.nl/en/blog/2018-04-21-more-accessible-markup-with-display-contents)
- [Get Ready for `display: contents`](https://css-tricks.com/get-ready-for-display-contents/)
- https://caniuse.com/#feat=css-display-contents

## Float
- [How browsers position floats](http://float-layout.glitch.me/)

## Viewport units
- [The Unexpected Power of Viewport Units in CSS](https://www.lullabot.com/articles/unexpected-power-of-viewport-units-in-css)

## `position: sticky`
- https://developer.mozilla.org/en-US/docs/Web/CSS/position#Sticky_positioning
- [position: sticky is Amazing](https://gedd.ski/post/position-sticky/)
- [An event for CSS position:sticky](https://developers.google.com/web/updates/2017/09/sticky-headers)
- [Build Multiple Stacking Sticky Sidebars with Pure CSS and Bootstrap 4](https://scotch.io/tutorials/build-multiple-stacking-sticky-sidebars-with-pure-css-and-bootstrap-4)
- [Position: stuck; — and a Way to Fix It](https://uxdesign.cc/position-stuck-96c9f55d9526) - The shortcomings of position: sticky; when working with overflow.

### Examples
- https://codepen.io/wortmann/pen/BNNZLb
- https://codepen.io/simevidas/pen/JbdJRZ
- http://jsfiddle.net/psflannery/t2n3qkvh/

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

## Internet Explorer
### Scrollbars
- https://developer.mozilla.org/en-US/docs/Web/CSS/-ms-overflow-style
- https://msdn.microsoft.com/en-us/library/windows/apps/hh441298.aspx

### Remove clear "X" on text inputs
```css
input[type=text]::-ms-clear {
  display: none;
}

input[type=text]::-ms-reveal {
  display: none;
}
```
- https://stackoverflow.com/questions/13481577/how-can-i-disable-the-clear-button-that-ie10-inserts-into-textboxes

## Chrome
### Remove clear "X" on search inputs
```css
::-webkit-search-decoration,
::-webkit-search-cancel-button,
::-webkit-search-results-button,
::-webkit-search-results-decoration { 
  display: none; 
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

## 2D and 3D Transforms
- http://franklinta.com/2014/09/08/computing-css-matrix3d-transforms/
- https://dev.opera.com/articles/understanding-the-css-transforms-matrix/
- http://www.useragentman.com/matrix/#

## Colors
- [Material colors](https://material.io/guidelines/style/color.html)
- Dark colors
  - `#000000`, `#212121`, `#303030`, `#424242`
  - `#272c30`, `#22272a`, `#1d2223`
- [A Nerd’s Guide to Color on the Web](https://css-tricks.com/nerds-guide-color-web/)
- [Human Friendly Colours using HSL](https://medium.com/samsung-internet-dev/human-friendly-colours-using-hsl-4944bcdb6e27)

## Icons
- https://material.io/icons/
  - http://google.github.io/material-design-icons/
- https://fortawesome.github.io/Font-Awesome/icons/

## Examples
- See: [[Examples|CSS Examples]]
- [Pure CSS scrolling shadows with background-attachment: local](http://lea.verou.me/2012/04/background-attachment-local/)
- [CSS only Responsive Tables](http://dbushell.com/2016/03/04/css-only-responsive-tables/)

## Resources
- [Browser style defaults](http://codepen.io/techniq/pen/aOJMZy)
- [Device metrics](https://design.google.com/devices/)
- [Specificity calculator](http://specificity.keegan.st/)
- [Learn CSS Layout](http://learnlayout.com/)
- [Don't overthink grids](https://css-tricks.com/dont-overthink-it-grids/)
- https://github.com/AllThingsSmitty/css-protips
- http://alistapart.com/article/axiomatic-css-and-lobotomized-owls
- http://desandro.github.io/3dtransforms/docs/introduction.html
- http://cssreference.io/
- [The invisible parts of CSS](https://madebymike.com.au/writing/the-invisible-parts-of-css/)