```
// grid config description
var gridConfig = {
	targetID: {String} - elementTargetID,
	theme: [String=AXGrid] - CSS Class 이름,
	fixedColSeq: [Number=0],
	fitToWidth: [Boolean=false]
        width: [Number["px", '%']="auto"] - "100%", "500px", "auto"지정하면 트리의 너비만큼 단일 컬럼의 너비가 자동 맞춤 처리됩니다.
        align: [String="left"[left, center, right]] - 정렬방식 지정
};
```

```
Required value : {}
Option value : []

key : {data type} - description
key : [data type = Default value] - description
key : [data type = Default value[value1, value2, value3 ... value N ]] - description
key : [data type[postfix1, postfix2 ... postfix N] = Default value] - description
```


방식으로 기술합니다.