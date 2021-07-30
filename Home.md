dc.js 를 기반으로하여 cloudChart, multiChart 타입이 추가된 차트


# SCHEMA

## 필수 스키마

### data

기본적으로 {key: [], value: number} 의 형태이며 "heatmap" 을 제외하고 key[0] 가 key 이고 key[1] 가 'x'축 값을 나타냄, "heatmap" 의 경우 key[0] "x축", key[1] "y축", value "color" 로 표기

```jsx
[
    { "key": ["티셔츠", "20200201"], "value": 860},
    { "key": ["팬츠", "20200201"], "value": 635},
    { "key": ["풀오버", "20200201"], "value": 462},
    { "key": ["원피스", "20200201"], "value": 454},
    { "key": ["베스트", "20200201"], "value": 63},
    { "key": ["티셔츠", "20200203"], "value": 3547},
    { "key": ["팬츠", "20200203"], "value": 3228},
    { "key": ["원피스", "20200203"], "value": 2184},
    ...
]
```

### type

chart type "**pieChart**", "**cloudChart**", "**composite**", "**heatmap**" 로 구성됨

## 기본 스키마 (heatmap 제외)

### legends

legend로 표기될 이름 또는 화면상에 표기될 이름을 나타냄, 정의하지 않을시 데이터 key로 표기

```jsx
{
    "티셔츠": "티셔츠",
    "팬츠": "팬츠",
    "풀오버": "풀오버",
    "원피스": "원피스"
}
```

### colors

차트에서 표기될 색상을 지정, 정의하지 않을시 지정된 색상을 데이터 순서대로 표기

```jsx
{
    "티셔츠": "#1f77b4",
    "팬츠": "#ff7f0e",
    "풀오버": "#2ca02c",
    "원피스": "#d62728",
    "스커트": "#9467bd",
    "블라우스": "#8c564b",
    "가디건": "#e377c2",
    "셔츠": "#7f7f7f",
    "자켓": "#bcbd22",
    "베스트": "#17becf"
  }
```

## 차트별

[pieChart](https://github.com/odj0220/angular-dj-chart/wiki/pieChart)

[cloudChart](https://www.notion.so/cloudChart-ccf3afd7092f4811bb9c8f8cb6ffcdf3)

[composite](https://www.notion.so/composite-086476fd371e42debf621bed3ce5a1cf)

[dcChart](https://www.notion.so/dcChart-2609315ec0af4f2e84f998938995c5c6)

# WISE-CHART-OPTION

## create

json object를 이용하여 생성. type 별로 필요한 옵션이 정의 되어있음

```tsx
compositeChart = new WiseChartOption({
	type: 'composite',
  seriesTypes: {
		'티셔츠': 'lineSymbol',
    '원피스': 'stepLine',
    '팬츠': 'line',
    '풀오버': 'symbol',
    '스커트': 'line',
    '가디건': 'line',
    '블라우스': 'symbol'
  },
  yAxisOptions: [
    {
      axisLabel: '판매량',
      keys: ['티셔츠', '원피스'],
      domain: [200, 5000]
    },
    {
      axisLabel: '판매량2',
      keys: ['팬츠', '가디건', '스커트'],
      domain: [0, 5000]
    },
    {
      axisLabel: '판매량3',
      keys: ['풀오버', '블라우스'],
      domain: [0, 2000]
    }
  ],
  xAxisOption: {
    axisLabel: '날짜 (일)',
    type: 'date',
    dateFormat: 'YYYYMMDD',
    dateTickFormat: 'YYYY-MM-DD',
  }
})
```

## setData()

create시 data를 json에 포함하여 생성할 수 있지만 데이터가 갱신 되거나 비동기로 받을때 setData를 이용하여 데이터를 적용

```tsx
this.compositeChart = new WiseChartOption(...);
this.compositeChart.setData(data)
```

## setAxisOption()

wise-chart 내부에서 사용되는 함수로 wiseChartOption에 "data" 와 "yAxisOptions" 가 설정 되어 있을 경우만 정상 동작 가능

```tsx
if (option.type === 'composite') {
  option.setAxisOption();
}
```

## getKeys()

현재 차트의 key 목록을 반환, "data" 가 set 되어 있을 경우만 정상 동작

```tsx
this.compositeChart = new WiseChartOption(...);
const keys = this.compositeChart.getKeys();
```

## getLegends()

차트에 반영된 데이터를 이용하여 legend를 생성 할 수 있는 정보를 리턴

```tsx
this.compositeChart = new WiseChartOption(...);
const legendList = this.compositeChart.getLegends();
```