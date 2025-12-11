# $watch와 $watchCollection
AngularJS에서 데이터 변화를 감지하려면 `$scope.$watch()` 또는 `$scope.$watchCollection()`을 사용합니다.  
두 함수 모두 "값이 바뀌면 감지해서 콜백 실행"이라는 공통 목적을 갖지만, **감시 범위와 방식이 크게 다릅니다.**  

## 1. `$watch` - 원하는 표현식의 변화를 감시
### ✔ 개념
`$watch`는 <b>지정한 표현식(expression)</b>의 결과가 달라질 때마다 콜백을 실행합니다.
* 표현식: 변수명, 함수 호출, 계산식 등 무엇이든 가능
* 단일 값뿐 아니라 객체/배열도 감시 가능

### ✔ 기본 동작 방식
``` javascript
$scope.$watch('someValue', function(newVal, oldVal) {
    console.log('someValue changed!');
});
```