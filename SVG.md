## Tutorials
- [Styling SVG <use> Content with CSS](http://tympanus.net/codrops/2015/07/16/styling-svg-use-content-css/)
- [SVG Basics—Creating Paths With Curve Commands](http://vanseodesign.com/web-design/svg-paths-curve-commands/)
- [How to create a radial progress bar with SVG](http://bytes.babbel.com/en/articles/2015-03-19-radial-svg-progressbar.html)
- [An SVG Primer for Today's Browsers](https://www.w3.org/Graphics/SVG/IG/resources/svgprimer.html)
- [SVGs beyond mere shapes](https://www.visualcinnamon.com/2016/04/svg-beyond-mere-shapes.html)

Videos
- [Chris Coyier - The Wonderful World of SVG](https://www.youtube.com/watch?v=tsGa-gcckwY&index=104&list=LL8LsnaSFWksRxzKE_BhIxrw)
- [Front End Center — Why Inline SVG is Best SVG](https://www.youtube.com/watch?v=af4ZQJ14yu8)

## Viewbox
- https://codepen.io/thebabydino/pen/BozOYj/

## Animation
- [Animated line drawing in SVG](https://jakearchibald.com/2013/animated-line-drawing-svg/)
- [SVG Line Animation for the Uninitiated](https://medium.com/bitmatica-lab/svg-line-animation-for-the-uninitiated-5a65d91c6044#.p2r79byhx)
- [Weighing SVG Animation Techniques (with Benchmarks)](https://css-tricks.com/weighing-svg-animation-techniques-benchmarks/)

## Trace bitmaps
- http://potrace.sourceforge.net/
- DragPotrace
- https://github.com/migvel/color_trace
- https://github.com/Iwasawafag/node-potrace
- http://stackoverflow.com/questions/1861382/convert-png-to-svg
- https://github.com/jankovicsandras/imagetracerjs
- https://github.com/dunvi/potrace-js

## Filters
- [An SVG Primer for Today's Browsers - Filters](https://www.w3.org/Graphics/SVG/IG/resources/svgprimer.html#filters)

## Examples
### Multiline text
- [Multiline SVG Text](https://www.safaribooksonline.com/library/view/svg-text-layout/9781491933817/ch04.html#callout_multiline_svg_text_CO1-7)
- [Auto line-wrapping in SVG text](http://stackoverflow.com/questions/4991171/auto-line-wrapping-in-svg-text)

### Paths
- https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths
- [Cubic Bézier Curve](http://blogs.sitepointstatic.com/examples/tech/svg-curves/cubic-curve.html)
- [SVG Path Builder](http://codepen.io/anthonydugois/full/mewdyZ)
- [SVG Path Mini-Language](https://www.dashingd3js.com/svg-paths-and-d3js#svg-mini-language-div)
- [SVG Path Lines](https://roadtolarissa.com/blog/2015/02/22/svg-path-strings/)
- [SVG Paths and D3](https://www.dashingd3js.com/svg-paths-and-d3js)

### Stroke single side
- [How to set a stroke-width:1 on only certain sides of SVG shapes?](https://stackoverflow.com/questions/8976791/how-to-set-a-stroke-width1-on-only-certain-sides-of-svg-shapes)

### Filters
#### Dropshadow
```svg
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="-50 -50 200 200">
  <title>svg arrow with dropshadow</title>
  <desc>An svg example of an arrow shape with a dropshadow filter applied. The dropshadow filter effect uses feGaussianBlur, feOffset and feMerge.</desc>
  <defs>
    <filter id="dropshadow" height="130%">
      <feGaussianBlur in="SourceAlpha" stdDeviation="3"/> 
      <feOffset dx="2" dy="2" result="offsetblur"/>
      <feComponentTransfer>
        <feFuncA type="linear" slope="0.2"/>
      </feComponentTransfer>
      <feMerge> 
        <feMergeNode/>
        <feMergeNode in="SourceGraphic"/> 
      </feMerge>
    </filter>
  </defs>
  <polygon points="58.263,0.056 100,41.85 58.263,83.641 30.662,83.641 62.438,51.866 0,51.866 0,31.611 62.213,31.611 30.605,0 58.263,0.056" fill="#EEE" filter="url(#dropshadow)"/>
</svg>
```
See: [example](http://xn--dahlstrm-t4a.net/svg/filters/arrow-with-dropshadow-lighter.svg)

## Libraries
- https://github.com/maxwellito/vivus - JavaScript library to make drawing animation on SVG
  - https://maxwellito.github.io/vivus-instant/
- https://github.com/maxwellito/triangulart - Dummy graphic editor to make isometric illustrations
- https://github.com/fontello/svgpath - Low level toolkit for SVG paths transformations. Sometimes you can't use transform attributes and have to apply changes to svg paths directly.

## Tools
- http://nytimes.github.io/svg-crowbar/
- https://alexjlockwood.github.io/ShapeShifter/