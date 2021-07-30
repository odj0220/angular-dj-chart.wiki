dcChart를 사용하고 싶을때 사용합니다. 필수요소로 "dcChart" 가 필요하며 원하는 차트 타입을 입력합니다.

## dcChart (필수)

render할 차트 타입을 입력합니다. 

# Example

```jsx
const ndx = crossfilter(data);
const runDimension = ndx.dimension(d => +d.Run);
const speedSumGroup = runDimension.group().reduceSum(d => d.Speed * d.Run / 1000);

this.dcChart = new DjChartOption({
	**type: 'dcChart',
  dcChart: 'barChart',**
  x: d3.scaleLinear().domain([6, 20]),
  brushOn: false,
  yAxisLabel: 'This is the Y Axis!',
  dimension: runDimension,
  group: speedSumGroup
});
```