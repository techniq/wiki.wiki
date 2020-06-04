### Development
- git
  - Checkout `master`
  - Merge `upstream/master`
  - Push `master`
  - Create new branch off master (ex. `issue-218`)
- `lerna bootstrap` from the top level
- `cd packages/vx-demo`
- `npm run dev`
- Run `npm run build` anytime you make a change to another project (ex. `packages/vx-text`)

## Examples to port
- https://github.com/d3/d3/wiki/gallery
- https://bl.ocks.org/mbostock
- https://bl.ocks.org/nbremer
- https://github.com/williaster/data-ui
- https://vega.github.io/vega/examples/
- https://react-move.js.org/#/examples/pie-charts
- http://mbtaviz.github.io/
- https://swimlane.github.io/ngx-charts/#/ngx-charts/
- https://www.pinterest.com/nadiehbremer/
- https://www.pinterest.com/pin/474074298257577626/?lp=true
- https://zoomcharts.com/en/chart-types/
- http://js.cytoscape.org/
- https://github.com/NPashaP/Viz
- https://antv.alipay.com/zh-cn/g2/3.x/demo/index.html
- https://ui.toast.com/tui-chart/

### Tree (Node-link diagram)
- [ ] [Search Collapsible Tree](https://bl.ocks.org/jjzieve/a743242f46321491a950)
- [ ] http://vizuly.io/product/weighted-tree/?demo=d3js
- [ ] https://vega.github.io/vega/examples/radial-tree-layout/
  - [ ] Support orthogonal and curve links
    - [ ] https://stackoverflow.com/questions/10247800/tree-dendrogram-with-elbow-connectors-in-d3
    - [ ] http://bl.ocks.org/emmasaunders/5a3ec2a4dd08e12d87b4d3959df7d897
    - [ ] https://bl.ocks.org/mbostock/4600693
    - [ ] http://bl.ocks.org/goodmami/fd03b250588e1e1143bd
  - [ ] Interactive example with extent, radius, etc
- [ ] Bracket
  - [ ] http://bl.ocks.org/jdarling/2503502
  - [ ] https://bl.ocks.org/aparedes/2c2f0dac6100b2b668e9886f39c14725
  - [ ] http://bl.ocks.org/jdarling/2503502
  - [ ] https://bl.ocks.org/mbostock/2966094
  - [ ] (https://bl.ocks.org/mbostock/2429963
- Elbows
  - [ ] https://bl.ocks.org/tlfrd/3dedf0369f7d67843be17961550218d9
- [ ] https://bl.ocks.org/mbostock/1093025
- [ ] [Dendrogram + Grouped Horizontal Bar Chart](https://bl.ocks.org/dahis39/f28369f0b17b456ac2f1fa9b937c5002)
- [ ] [D3.js Drag and Drop, Zoomable, Panning, Collapsible Tree with auto-sizing.](http://bl.ocks.org/robschmuecker/7880033)

### Partition (Adjacency diagram)
- Need to create a `<Partition />` for d3-hierarchy [partition](https://github.com/d3/d3-hierarchy#partition)
- [Sunburst Partition](https://bl.ocks.org/mbostock/4063423)
  - [Zoomable Sunburst](https://bl.ocks.org/mbostock/4348373)
    - https://bl.ocks.org/maybelinot/5552606564ef37b5de7e47ed2b7dc099
    - https://www.jasondavies.com/coffee-wheel/
  - https://bl.ocks.org/kerryrodden/7090426
- http://vizuly.io/product/sunburst/
- http://mbostock.github.io/d3/talk/20111018/partition.html
- https://github.com/nicgirault/circosJS
- [Zoomable Icicle](https://bl.ocks.org/mbostock/1005873)

### Treemap (Enclosure diagram)
- Need to create a `<Treemap />` for d3-hierarchy [treemap](https://github.com/d3/d3-hierarchy#treemap)
- https://bl.ocks.org/mbostock/4063582
- http://mbostock.github.io/d3/talk/20111018/treemap.html
- https://www.enpicom.com/visual-lab/tcga-visual-exploration-gender-race-age/
- https://bl.ocks.org/mbostock/972398

### Pack (Enclosure diagram)
- Need to create a `<Pack />` for d3-hierarchy [pack](https://github.com/d3/d3-hierarchy#pack)
- https://bl.ocks.org/mbostock/4063530
- http://mbostock.github.io/d3/talk/20111116/pack-hierarchy.html
- https://www.visualcinnamon.com/occupations
- [Rainbow pack](https://bl.ocks.org/mbostock/b07f8ae91c5e9e45719c)

### Histogram ([issue](https://github.com/hshoff/vx/issues/187))
- https://github.com/d3/d3-array/blob/master/README.md#histograms
- https://bl.ocks.org/mbostock/3048450
- https://bl.ocks.org/d3noob/96b74d0bd6d11427dd797892551a103c
- http://bl.ocks.org/nnattawat/8916402

### Sankey / bipartite
- https://github.com/d3/d3-sankey
- https://github.com/ilyabo/d3-bipartite
- https://bost.ocks.org/mike/sankey/
- http://bl.ocks.org/NPashaP/cd80ab54c52f80c4d84cad0ba9da72c2

### Chord
- https://github.com/d3/d3-chord
https://github.com/nbremer/d3-loom
- https://bl.ocks.org/mbostock/4062006
- https://bl.ocks.org/mbostock/1046712
- https://www.visualcinnamon.com/2014/12/using-data-storytelling-with-chord.html
  - http://bl.ocks.org/nbremer/864b11eb83aac3a1f6a2
- https://www.visualcinnamon.com/2016/06/orientation-gradient-d3-chord-diagram.html

### Stream Diagram
- http://vizuly.io/product/stream-diagram/

### Time 
- gantt, swimlane, ...
- https://github.com/jiahuang/d3-timeline
- https://github.com/flrs/visavail
- https://vega.github.io/vega/examples/timelines/
- https://github.com/commodityvectors/d3-timeline
- https://developers.google.com/chart/interactive/docs/gallery/ganttchart
- http://madscript.com/react-timesheet/
- https://github.com/d-band/gantt
- http://www.orbifold.net/DataViz/d3/best/Timeline%20III.html

### Annotation
- [d3-annotation: Encircling Example](https://bl.ocks.org/susielu/24ad9f80b9b681ce967f6005a03384f3)

### Matrix
- https://vega.github.io/vega/examples/reorderable-matrix/
- https://bost.ocks.org/mike/miserables/

### Word cloud
- https://vega.github.io/vega/examples/word-cloud/

### Beeswarm
- https://vega.github.io/vega/examples/beeswarm-plot/

### Heatmap
- https://vega.github.io/vega/examples/heatmap/
- https://vega.github.io/vega/examples/annual-temperature/
- http://bl.ocks.org/oyyd/859fafc8122977a3afd6
- https://github.com/WZBSocialScienceCenter/d3-balloon

## Threshold Encoding
- https://bl.ocks.org/mbostock/3970883
- https://codepen.io/beacrea/pen/reywxz?editors=0010

### Brush
- https://vega.github.io/vega/examples/overview-plus-detail/
- https://vega.github.io/vega/examples/brushing-scatter-plots/
- [Brush & Zoom II](https://bl.ocks.org/mbostock/f48fcdb929a620ed97877e4678ab15e6)

### Crossfilter
- https://vega.github.io/vega/examples/crossfilter-flights/

### Zoom
- https://vega.github.io/vega/examples/zoomable-scatter-plot/
- [Zoom Transitions](https://bl.ocks.org/mbostock/b783fbb2e673561d214e09c7fb5cedee)

### Interactive Legend
- https://vega.github.io/vega/examples/interactive-legend/

### Transitions
- https://mbostock.github.io/d3/talk/20111116/#11
- [Scatter Plot with Menus](http://bl.ocks.org/curran/8c131a74b85d0bb0246233de2cff3f52)
- [D3 Scatterplot (Animations)](http://bl.ocks.org/WilliamQLiu/bd12f73d0b79d70bfbae)
- [Hierarchical Bar Chart](https://bl.ocks.org/mbostock/1283663)
- [Text Transition I](https://bl.ocks.org/mbostock/7004f92cac972edef365)
- [Donut Transitions](https://bl.ocks.org/mbostock/4341417)

### Waterfall
- http://andreaferretti.github.io/paths-js-react-demo/
- [Waterfall](https://bl.ocks.org/mbostock/c957dc9c1f8a0bae58d5)

### Gauge / Progress
- https://codepen.io/dabrorius/pen/dWmOgB
- http://bl.ocks.org/msqr/3202712
- http://bl.ocks.org/ameyms/9184728
- https://codepen.io/shellbryson/pen/KzaKLe

### Box plot
- https://bl.ocks.org/mbostock/4061502

### Bullet charts
- https://bl.ocks.org/mbostock/4061961

### Maps
- http://mbostock.github.io/d3/talk/20111116/airports.html
- https://bl.ocks.org/mbostock/5731578
- http://bl.ocks.org/bycoffe/5575904
  - https://github.com/d3/d3-polygon

### Voronoi
- http://bl.ocks.org/njvack/1405439

### Pie
- https://bl.ocks.org/mbostock/1346410
- [Hierarchical Pie Chart](http://bl.ocks.org/adewes/4710330)
- [Multi-level Drill-down Pie Chart in D3](https://codepen.io/ademps/pen/mlHyC)
  - https://github.com/danbrellis/D3v4-Multi-level-Drill-down-Donut-Chart

### Radial
- [Radial Plot](https://bl.ocks.org/mbostock/4583749)
- [Radial Stacked Bar](https://bl.ocks.org/mbostock/6fead6d1378d6df5ae77bb6a719afcb2)
- https://github.com/vasturiano/d3-radial-axis

## Bar
- http://bl.ocks.org/dougdowson/9732115

### Text
- [Text Along a Path](https://bl.ocks.org/mbostock/2565344)
- [Animated textPath](https://bl.ocks.org/mbostock/3151228)

### Circular brush
- https://github.com/emeeks/d3.svg.circularbrush

### react-move
- https://sghall.github.io/resonance/#/redux-examples/states-by-age
- https://bl.ocks.org/herrstucki/27dc76b6f8411b4725bb
- https://bocoup.com/blog/smoothly-animate-thousands-of-points-with-html5-canvas-and-d3
- https://codepen.io/clindsey/post/animating-svg-charts-built-with-react-and-d3
- http://blockbuilder.org/denjn5/00a57e89c67906897b6eede56219170e
- [Polar Clock II](https://bl.ocks.org/mbostock/b89c89ec6b58435956a1)
- [Polar Clock III](https://bl.ocks.org/mbostock/c150b717e18d387e1b98)
- [The Amazing Pie](https://bl.ocks.org/mbostock/4341574)
- [Manual Axis Interpolation](https://bl.ocks.org/mbostock/2983699)
- https://bl.ocks.org/mbostock/999346
- http://bl.ocks.org/bycoffe/c3849a0b15234d7e32fc
- https://tkh44.github.io/data-driven-motion/#/demos

### Animations
- https://github.com/Swizec/react-d3-enter-exit-transitions
- [d3.js sin waves](http://bl.ocks.org/enjalot/1457934)
- [d3.js: A Sine Graph](http://bl.ocks.org/dsc/3759676)

### Calendar
- https://ecomfe.github.io/echarts-examples/public/editor.html?c=calendar-effectscatter

### tooltip
- https://codesandbox.io/s/kw02m019mr

### vx-mock-data
- https://raw.githubusercontent.com/vega/ipyvega/master/notebooks/cars.json

### textures
- http://riccardoscalco.github.io/textures/

### bump charts
- [Stacked Bump Charts](https://roadtolarissa.com/stacked-bump/)
- [Bumps Chart](https://bl.ocks.org/johnwalley/a0734cf335b44365026adae40cce5945)
- [Bump Chart (Major League Soccer v3)](http://bl.ocks.org/cjhin/b7a5f24a0853524414b06124c559961a)

### flame graph
- https://github.com/spiermar/d3-flame-graph
  - https://gist.github.com/spiermar/bdcf1a0f5e641f52c2e455f875b62a31
- https://github.com/cimi/d3-flame-graphs
- https://codesandbox.io/s/931okv9oky