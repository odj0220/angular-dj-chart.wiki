## padding (선택, 2)

글자간 간격을 나타냄, 기본값은 2로 설정되어 있으며 0~5까지 설정할 수 있음

## tooltip (선택, null)

mouseover시 표기할 정보를 html string으로 retun하면 되고 (data)를 제공

## onClick (선택, 기본필터)

onClick funtion을 override 하기위해 사용하며 (data, mouseEvent) 를 제공 

# Example

```tsx
cloudChart = new WiseChartOption({
	data: [
    {"key": ['베스트'], "value": 603},
    {"key": ['이너탑'], "value": 533},
    {"key": ['트렌치코트'], "value": 449},
    {"key": ['코트'], "value": 420},
    {"key": ['패딩'], "value": 356},
    {"key": ['상하세트'], "value": 304},
    {"key": ['퍼'], "value": 267},
    {"key": ['오픈베스트'], "value": 238},
    {"key": ['아우터 이너세트'], "value": 131},
    {"key": ['치마바지'], "value": 119}
  ],
	type: 'cloudChart',
	colors: {
    '베스트': '#1f77b4',
    '이너탑': '#ff7f0e',
    '트렌치코트': '#2ca02c',
    '코트': '#d62728',
    '패딩': '#9467bd',
    '상하세트': '#8c564b',
    '퍼': '#e377c2',
    '오픈베스트': '#7f7f7f',
    '아우터 이너세트': '#bcbd22',
    '치마바지': '#17becf'
  },
	padding: 1,
	tooltip: data => {
		return `<span>${data.key}</span>: <span>${data.value}</span>`;
	},
	onClick: (data, mouseEvent) => {
		alert(data.value);
	}
})
```

```html
<wise-chart [option]="cloudChart">
```