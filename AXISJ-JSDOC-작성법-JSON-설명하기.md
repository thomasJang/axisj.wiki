```
// grid config description
var gridConfig = {
	targetID: {String} - elementTargetID,
	theme: [String=AXGrid] - CSS Class 이름,
	fixedColSeq: [Number=0],
	fitToWidth: [Boolean=false]
};
```

```
Required value : {}
Option value : []

key : {data type} - description
key : [data type = Default value] - description
key : [data type = Default value[value1, value2, value3 ... value N ]] - description
```

```
Example

key : "nodeName", //{String} - 컬럼에 매치될 item 의 키
width : "100%",   //[Number="auto"] - "auto"지정하면 트리의 너비만큼 단일 컬럼의 너비가 자동 맞춤 처리됩니다.
align : "left",   //[String="left"[left, center, right]] - 정렬방식 지정
```

방식으로 기술합니다.