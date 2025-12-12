# $watch와 $watchCollection
AngularJS에서 데이터 변화를 감지하려면 `$scope.$watch()` 또는 `$scope.$watchCollection()`을 사용합니다.  
두 함수 모두 "값이 바뀌면 감지해서 콜백 실행"이라는 공통 목적을 갖지만, **감시 범위와 방식이 크게 다릅니다.**  

## 1. `$watch` - 원하는 표현식의 변화를 감시
### ✔ 개념
`$watch`는 <b>지정한 표현식(expression)</b>의 결과가 달라질 때마다 콜백을 실행합니다.
* 표현식: 변수명, 함수 호출, 계산식 등 무엇이든 가능
* 단일 값뿐 아니라 객체/배열도 감시 가능
<br>

``` javascript
$scope.$watch(watchExpression, listener, [objectEquality]);
```
* `watchExpression` - 감시할 대상 (변수, 함수, 표현식)
* `listener` - 값이 바뀌었을 때 실행되는 함수
* `objectEquality` - 깊은 비교 여부 (true/false, 기본값: false)
<br>

### ✔ 기본 동작 방식
``` javascript
$scope.$watch('someValue', function(newVal, oldVal) {
    console.log('someValue changed!');
});
```
<br>

### ✔ primitive 값 감시 예제
``` javascript
$scope.count = 0;

$scope.$watch('count', function (newVal, oldVal) {
    console.log(newVal, oldVal);
});
```
``` javascript
$scope.count = 1; // 1 0
$scope.count = 2; // 2 1
```
숫자, 문자열, boolean 같은 primitive 값은 **문제없이 감지**  
<br>

### ✔ 객체 / 배열 감시 예제
``` javascript
$scope.user = { name: 'Tom' };

$scope.$watch('user', function () {
    console.log('user changed');
});
```
내부 값 변경은 감지되지 않음
``` javascript
$scope.user.name = 'Jane'; // 감지 안 됨
```
`$watch`는 기본적으로 **참조(reference)만 비교**하기 때문에 객체 자체를 새로 할당하면 감지
``` javascript
$scope.user = { name: 'Jane' }; // user changed
```
<br>

### ✔ 깊은 비교 옵션 (objectEquality)
``` javascript
$scope.$watch('user', function() {
    console.log('user changed');
}, true);
```
`$watch`의 3번째 인자로 `true`를 받으면 **깊은 비교**를 합니다.
* 객체 내부 속성까지 **모두 비교**
* 내부 값 변경도 감지 가능  

`$watch`는 배열이 완전히 동일한 내용의 다른 배열로 교체될 때 실행되는 유일한 함수입니다.
``` javascript
// $scope.$watch('myArray', function(...) {...});
$scope.myArray = ["Apples", "Bananas", "Orange"];
var newArray = [];
newArray.push("Apples");
newArray.push("Bananas");
newArray.push("Orange");
$scope.myArray = newArray; // 감지됨
```

#### ❗ 단점
* 객체 전체를 매번 순회
* **성능 비용이 매우 큼**
<br>

## 2. `$watchCollection` - 컬렉션(배열/객체) 전용 감시
