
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




## Tooltip
- Consider using portal to solve z-index / [stacking context](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Positioning/Understanding_z_index/The_stacking_context) problem