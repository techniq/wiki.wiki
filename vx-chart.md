## data-ui
```jsx
<XYChart
  ariaLabel="Bar chart showing ..."
  width={width}
  height={height}
  margin={{ top, right, bottom, left }}
  xScale={{ type: 'time' }}
  yScale={{ type: 'linear' }}
  renderTooltip={({ event, datum, data, color }) => (
    <div>
      <strong style={{ color }}>{datum.label}</strong>
      <div>
        <strong>x </strong>
        {datum.x}
      </div>
      <div>
        <strong>y </strong>
        {datum.y}
      </div>
    </div>
  )}
  snapTooltipToDataX
>
  <LinearGradient id="my_fancy_gradient" from={startColor} to={endColor} />
  <XAxis label="X-axis Label" />
  <YAxis label="Y-axis Label" />
  <BarSeries data={timeSeriesData} fill="url('#my_fancy_gradient')" />
  <CrossHair showHorizontalLine={false} fullHeight stroke="pink" />
</XYChart>
```
- https://github.com/williaster/data-ui/tree/master/packages/xy-chart

## react-vis
```jsx
<XYPlot
  width={300}
  height={300}>
  <HorizontalGridLines />
  <LineSeries
    color="red"
    data={[
      {x: 1, y: 10},
      {x: 2, y: 5},
      {x: 3, y: 15}
    ]}/>
  <XAxis title="X" />
  <YAxis />
</XYPlot>
```
- https://uber.github.io/react-vis/documentation/api-reference/xy-plot
- No tooltips? - https://github.com/uber/react-vis/blob/master/docs/hint.md

## Victory
```jsx
const data2013 = [
  {quarter: 1, earnings: 15000},
  {quarter: 2, earnings: 12500},
  {quarter: 3, earnings: 19500},
  {quarter: 4, earnings: 13000}
];

const data2014 = [
  {quarter: 1, earnings: 11500},
  {quarter: 2, earnings: 13250},
  {quarter: 3, earnings: 20000},
  {quarter: 4, earnings: 15500}
];

const data2015 = [
  {quarter: 1, earnings: 18000},
  {quarter: 2, earnings: 13250},
  {quarter: 3, earnings: 15000},
  {quarter: 4, earnings: 12000}
];

<VictoryChart
  domainPadding={20}
  theme={VictoryTheme.material}
>
  <VictoryAxis
    tickValues={[1, 2, 3, 4]}
    tickFormat={["Quarter 1", "Quarter 2", "Quarter 3", "Quarter 4"]}
  />
  <VictoryAxis
    dependentAxis
    tickFormat={(x) => (`$${x / 1000}k`)}
  />
  <VictoryStack>
    <VictoryBar
      data={data2012}
      x="quarter"
      y="earnings"
    />
    <VictoryBar
      data={data2013}
      x="quarter"
      y="earnings"
    />
    <VictoryBar
      data={data2014}
      x="quarter"
      y="earnings"
    />
    <VictoryBar
      data={data2015}
      x="quarter"
      y="earnings"
    />
  </VictoryStack>
</VictoryChart>
```
- https://formidable.com/open-source/victory/docs/

## Recharts
```jsx
<LineChart
  width={500}
  height={300}
  data={data}
  margin={{
    top: 5, right: 30, left: 20, bottom: 5,
  }}
>
  <CartesianGrid strokeDasharray="3 3" />
  <XAxis dataKey="name" />
  <YAxis />
  <Tooltip />
  <Legend />
  <Line type="monotone" dataKey="pv" stroke="#8884d8" activeDot={{ r: 8 }} />
  <Line type="monotone" dataKey="uv" stroke="#82ca9d" />
</LineChart>
```
- http://recharts.org/en-US/examples/SimpleLineChart
- `data` on container chart, `dataKey` to access props

```jsx
<BarChart
  width={500}
  height={300}
  data={data}
  margin={{
    top: 20, right: 30, left: 20, bottom: 5,
  }}
>
  <CartesianGrid strokeDasharray="3 3" />
  <XAxis dataKey="name" />
  <YAxis />
  <Tooltip />
  <Legend />
  <Bar dataKey="pv" stackId="a" fill="#8884d8" />
  <Bar dataKey="uv" stackId="a" fill="#82ca9d" />
</BarChart>
```
- Use `stackId` for stacked charts
- http://recharts.org/en-US/examples/StackedBarChart

## Bottmline Charts
- https://codesandbox.io/s/new-i6psz
- Uses context (WIP)
- Uses hooks

## React Timeseries Charts
```jsx
<ChartContainer timeRange={series1.timerange()} width={800}>
  <ChartRow height="200">
      <YAxis id="axis1" label="AUD" min={0.5} max={1.5} width="60" />
      <Charts>
          <LineChart axis="axis1" series={series1} column={["aud"]}/>
          <LineChart axis="axis2" series={series2} column={["euro"]}/>
      </Charts>
      <YAxis id="axis2" label="Euro" min={0.5} max={2.0} width="80"/>
  </ChartRow>
</ChartContainer>
```
- http://software.es.net/react-timeseries-charts/#/



## Tooltip
- Consider using portal to solve z-index / [stacking context](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Positioning/Understanding_z_index/The_stacking_context) problem