x, y 차트에 line, bar, symbol 등의 차트를 한번에 그릴 수 있는 차트 타입 

## seriesTypes (필수)

차트에 key 별 어떤 차트를 그릴지 선택. 

옵션은 "**line**", "**symbol**", "**bar**", "**stepLine**", "**lineSymbol**" , "**smoothLine**"

```jsx
{
	'티셔츠': 'bar',
  '팬츠': 'bar',
  '최고기온': 'line',
  '평균기온': 'line',
}
```

## seriesOptions (선택)

차트의 key 별 option을 선택 현재 가능한 옵션은 "**renderArea**", "**smooth**", "**lineWidth**", "**dashStyle**"

```jsx
{
	'티셔츠': {
		renderArea: true, // default: false
		smooth: false // default: false 
		lineWidth: 1.5 // default: 1.5, 선 굵기
		dashStyle: '3, 3' // default: null, 
											// (선, 공백) repeat
											// (5, 3, 2, 3) 이런식으로 가능 
	},
	'팬츠': {
		renderArea: true
	}
	'최고기온': {
		renderArea: true,
		smooth: true
	}
	'최저기온': {
		smooth: true
	}
}
```

## yAxisOptions (선택)

y축을 설정하는 옵션, y축을 여러개로 설정이 가능하며 어떤 series 별로 group 하여 표기할지를 설정 할 수 있음. 순서로 첫번째가 왼쪽에 위치하며 나머지는 오른쪽에 위치함. 옵션 미설정시 1개의 y축 생성

```jsx
[
	{
		axisLabel: '상품',
		keys: ['티셔츠', '팬츠'],
		domain: [0, 200], // 제외 가능하며 제외시 value 의 min, max
		prevTickText: '', // 제외 가능하며 tick 값 앞에 표기될 문자
		nextTickText: '%' // 제외 가능하며 tick 값 뒤에 표기될 문자
		size: 5 // seriesType 에 symbole이 포함되어 있을때 symbole의 크기
	},
	{
		axisLabel: '날씨',
		keys: ['최고기온', '평균기온'],
		domain: [-10, 40],
		nextTickText: '°C'
	}
]
```

## yAxisLabel (선택)

y축의 Label 에 표기될 문자를 설정, 만약 yAxisOption 이 있을경우 yAxisOption이 우선적으로 표기

## xAxisOption (선택)

x축을 설정하는 옵션

- axisLabel: x축에 표기될 label 설정
- type
    - date: x축이 date 타입일때 지정
    - linear: x축이 number 속성으로 range 표기가 필요할때 지정, domain 옵션 필요
    - ordinal: x축을 있는 그대로 표기할때 사용

- domain: type이 linear 일때 필요
- prevTickText: tick의 앞쪽에 나타날 문자를 지정 tickFormat 지정시 tickFormat 우선
- nextTickText: tick의 뒤쪽에 나타날 문자를 지정 tickFormat 지정시 tickFormat 우선
- dateFormat: type이 date 일때 필요 하며 data의 date format 형식
- dateTickFormat: type이 date 일때 필요 chart의 x축에 표기될 형식
- tickFormat: tick 표기를 변경하고 싶을때 사용 해당옵션 적용시 최우선으로 적용
- ticks: x축에 몇개의 tick을 표기할지 설정

```html
{
	axisLabel: '날짜 (일)',
	type: 'date', // 필수 'date', 'linear', 'ordinal'
	domain: [0, 200],
	prevTickText: '',
	nextTickText: '%',
	dateFormat: 'YYYYMMDD',
	dateTickFormat: 'YYYY-MM-DD',
	tickFormat: d => {
		return d;
	},
  ticks: 8
}
```

## highlight(선택)

chart에 강조 지점을 표기, Array[Object]

- domain (array, 필수):  강조할 x축 domain
- color (hex || string, default: blue): 색상
- label (string, 선택): highlight label
- opacity (0~1, default: .3): 투명도

```jsx
[
	{
		domain: ['20200930', '20201002'],
		color: 'skyblue',
		label: '추석연휴',
		opacity: .3
	}
]
```

## elasticLeftMagin (선택, true)

차트 왼쪽 margin을 axis에 맞춰서 자동으로 설정, 

false로 설정시 magins 에 적용된 left값 만큼 적용

## tooltip (선택, null)

mouseover시 표기할 정보를 html string으로 retun하면 되고 (data)를 제공

## onClick (선택, 기본필터)

onClick funtion을 override 하기위해 사용하며 (data, mouseEvent) 를 제공 

## renderArea (선택, false)

line, lineSymbol, smoothLine 일때 area 영역을 채워서 표현할지 유무

## smooth (선택, false)

line, lineSymbol 일때 라인을 smooth 하게 그릴지 선택

# Example

```tsx
composite = new DjChartOption({
  data:[
    {key: ['티셔츠', '20200201'], value: 860},
    {key: ['팬츠', '20200201'], value: 635},
    {key: ['풀오버', '20200201'], value: 462},
    {key: ['원피스', '20200201'], value: 454},
    {key: ['스커트', '20200201'], value: 317},
    {key: ['블라우스', '20200201'], value: 312},
    {key: ['가디건', '20200201'], value: 231},
    {key: ['셔츠', '20200201'], value: 136},
    {key: ['자켓', '20200201'], value: 109},
    {key: ['베스트', '20200201'], value: 63},
    {key: ['최고기온', '20200201'], value: 15},
    {key: ['평균기온', '20200201'], value: 10},
    {key: ['티셔츠', '20200203'], value: 3547},
    {key: ['팬츠', '20200203'], value: 3228},
    {key: ['원피스', '20200203'], value: 2184},
    {key: ['풀오버', '20200203'], value: 1941},
    {key: ['스커트', '20200203'], value: 1558},
    {key: ['블라우스', '20200203'], value: 1127},
    {key: ['가디건', '20200203'], value: 940},
    {key: ['자켓', '20200203'], value: 609},
    {key: ['셔츠', '20200203'], value: 476},
    {key: ['점퍼', '20200203'], value: 299},
    {key: ['최고기온', '20200203'], value: 16},
    {key: ['평균기온', '20200203'], value: 12},
    {key: ['티셔츠', '20200204'], value: 3290},
    {key: ['팬츠', '20200204'], value: 2874},
    {key: ['원피스', '20200204'], value: 1929},
    {key: ['풀오버', '20200204'], value: 1695},
    {key: ['스커트', '20200204'], value: 1345},
    {key: ['블라우스', '20200204'], value: 1018},
    {key: ['가디건', '20200204'], value: 843},
    {key: ['자켓', '20200204'], value: 556},
    {key: ['셔츠', '20200204'], value: 403},
    {key: ['점퍼', '20200204'], value: 252},
    {key: ['최고기온', '20200204'], value: 14},
    {key: ['평균기온', '20200204'], value: 11},
    {key: ['티셔츠', '20200205'], value: 2941},
    {key: ['팬츠', '20200205'], value: 2629},
    {key: ['원피스', '20200205'], value: 1750},
    {key: ['풀오버', '20200205'], value: 1518},
    {key: ['스커트', '20200205'], value: 1261},
    {key: ['블라우스', '20200205'], value: 932},
    {key: ['가디건', '20200205'], value: 760},
    {key: ['자켓', '20200205'], value: 561},
    {key: ['셔츠', '20200205'], value: 367},
    {key: ['점퍼', '20200205'], value: 251},
    {key: ['최고기온', '20200205'], value: 20},
    {key: ['평균기온', '20200205'], value: 15},
    {key: ['티셔츠', '20200206'], value: 2908},
    {key: ['팬츠', '20200206'], value: 2589},
    {key: ['원피스', '20200206'], value: 1760},
    {key: ['풀오버', '20200206'], value: 1489},
    {key: ['스커트', '20200206'], value: 1240},
    {key: ['블라우스', '20200206'], value: 914},
    {key: ['가디건', '20200206'], value: 762},
    {key: ['자켓', '20200206'], value: 555},
    {key: ['셔츠', '20200206'], value: 367},
    {key: ['점퍼', '20200206'], valu: 247},
    {key: ['최고기온', '20200206'], value: 18},
    {key: ['평균기온', '20200206'], value: 15},
  ],
  type: 'composite',
  colors: {
    '티셔츠': '#1f77b4',
    '팬츠': '#ff7f0e',
    '풀오버': '#2ca02c',
    '원피스': '#d62728',
    '스커트': '#9467bd',
    '블라우스': '#8c564b',
    '가디건': '#e377c2',
    '셔츠': '#7f7f7f',
    '자켓': '#bcbd22',
    '베스트': '#17becf',
		'최고기온': '#1f77b4',
    '평균기온': '#ff7f0e',
  },
  legends: {
    '티셔츠': '티셔츠',
    '팬츠': '팬츠',
    '풀오버': '풀오버',
    '원피스': '원피스',
    '스커트': '스커트',
    '블라우스': '블라우스',
    '가디건': '가디건',
    '셔츠': '셔츠',
    '자켓': '자켓',
    '베스트': '베스트',
    '점퍼': '점퍼',
    '최고기온': '최고기온',
    '평균기온': '평균기온',
  },
  seriesTypes: {
    '티셔츠': 'bar',
    '팬츠': 'bar',
    '풀오버': 'bar',
    '원피스': 'bar',
    '스커트': 'bar',
    '블라우스': 'bar',
    '가디건': 'bar',
    '셔츠': 'bar',
    '자켓': 'bar',
    '베스트': 'bar',
    '점퍼': 'bar',
    '최고기온': 'line',
    '평균기온': 'line'
  },
  seriesOptions: {
		'티셔츠': {
			renderArea: true, // boolean
			smooth: false // boolean
		},
		'팬츠': {
			renderArea: true
		},
		'최고기온': {
			renderArea: true,
			smooth: true
		},
		'최저기온': {
			smooth: true
		}
	},
	yAxisOptions: [
		{
			axisLabel: '판매수',
			keys: ['티셔츠', '팬츠', '풀오버', '원피스', '스커트','블라우스', '가디건', '셔츠', '자켓', '베스트','점퍼'],
			domain: [0, 3500]
		},
		{
			axisLabel: '날씨',
			keys: ['최고기온', '평균기온'],
			domain: [-10, 40],
			nextTickText: '°C'
		}
	],
	yAxisLabel: '날짜 (일)',
	tooltip: data => {
		return `<span>${data.key}</span>: <span>${data.value}</span>`;
	},
	onClick: (data, mouseEvent) => {
		alert(data.value);
	}
})
```

```html
<dj-chart [option]="composite">
```