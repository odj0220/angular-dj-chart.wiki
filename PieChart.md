## radius (선택, 80)
pie chart 의 반경을 width, height 중 작은 값을 기준으로 0~100 사이의 %로 설정

## innerRadius (선택, 30)
도넛 형태의 차트를 사용할때 사용하는 옵션으로 기본값은 30으로 되어 있으며 %를 나타냄, 0으로 설정시 중간이 비어있지 않은 상태로 나타나고 0~100 의 값을 설정할 수 있으며 100일때 차트가 보여지지 않음

## slicesCap (선택, null)
몇개까지 보여줄지 설정, 4로 설정시 4개 이후는 others로 모아서 표기

## slicesPercent (선택, null)
몇 % 까지 표기하고 나머지는 Others 로 표기할지 선택, 0~100% 사이 숫자 입력

## externalLabels (선택, 0)

pie chart 에서 label 을 밖으로 그릴지 선택

## onClick (선택, 기본필터)

onClick funtion을 override 하기위해 사용하며 (data, mouseEvent) 를 제공 

# Example

```tsx
pieChart = new WiseChartOption({
	data: [
		{key: ['봄'], value: 30802},
		{key: ['여름'], value: 20539},
		{key: ['겨울'], value: 12129},
    {key: ['가을'], value: 7439},
    {key: ['전체'], value: 8}
	],
	type: 'pieChart',
	innerRadius: 0
});
```

```html
<wise-chart [option]="pieChart">
```