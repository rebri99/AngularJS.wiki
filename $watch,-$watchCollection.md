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

### ✔ 기본 사용법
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
### ✔ 개념
`$watchCollection`은 **배열(Array)이나 객체(Object)처럼 "컬렉션" 구조의 변경만을 효율적으로 감지**하기 위해 만들어진 감시 함수입니다.
* **얕은(shallow) 비교**를 수행
* 컬렉션의 구조 변화에 집중 (요소 추가/삭제, 참조 변경 등)
* `$watch` + `objectEquality=true`보다 훨씬 가볍고 빠름  
<br>

### ✔ 기본 사용법
``` javascript
$scope.items = [1, 2, 3];

$scope.$watchCollection('items', function (newVal, oldVal) {
    console.log('items changed');
});
```
<br>

### ✔ 배열(Array) 감시 예제
1️⃣ **요소 추가 / 삭제 / 교체 → 감지됨**
``` javascript
$scope.items.push(4); // 감지됨
$scope.items.pop(); // 감지됨
$scope.items[0] = 10; // 감지됨
```
`$watchCollection`은 **배열의 길이와 각 인덱스의 참조**를 비교합니다.  
<br>

2️⃣ **내부 객체의 속성 변경 → 감지 안 됨**
``` javascript
$scope.items = [
    { name: 'Apple' }
];

$scope.$watchCollection('items', function () {
    console.log('items changed');
});

$scope.items[0].name = 'Banana'; // 감지 안 됨
```
* 배열의 **구조는 그대로**이고
* 내부 객체의 **속성만 변경**되었기 때문  
<br>

3️⃣ **배열 자체를 새로 할당 → 감지됨**
``` javascript
$scope.items = [{ name: 'Banana' }]; // 감지됨
```
<br>

### ✔ 객체(Object) 감시 예제
``` javascript
$scope.user = {
    name: 'Tom',
    age: 20
};

$scope.$watchCollection('user', function () {
    console.log('user changed');
});
```
1️⃣ **속성 추가 / 삭제 / 교체 → 감지됨**
``` javascript
$scope.user.age = 21; // 감지됨
$scope.user.city = 'Seoul'; // 감지됨
delete $scope.user.name; // 감지됨
```
`$watchCollection`은 **객체의 key 개수와 각 key의 참조**를 비교합니다.  
<br>

2️⃣ **중첩 객체 내부 변경 → 감지 안 됨**
``` javascript
$scope.user = {
    profile: {
        name: 'Tom'
    }
};

$scope.user.profile.name = 'Jane'; // 감지 안 됨
```
`profile` 객체 참조는 그대로이기 때문에 감지가 안 됩니다.
<br>
<br>

### ✔ `$watchCollection` vs `$watch (objectEquality=true)`
|항목|`$watchCollection`|`$watch(..., true)`|
|-----|-----|-----|
|비교 방식|얕은 비교|깊은 비교|
|감시 범위|컬렉션 구조|모든 내부 값|
|내부 객체 속성|❌|✅|
|성능|⭐ 빠름|❌ 느림|
|사용 목적|배열/객체 구조 변화|전체 데이터 무결성|
<br>

### ✔ `$watchCollection`이 딱 맞는 경우
✅ 배열에 **항목 추가/삭제**만 관심 있을 때  
✅ 객체에 **key 변경**만 감지하면 될 때  
✅ 성능이 중요한 화면 (리스트, 테이블, 반복 UI)  
``` javascript
$scope.$watchCollection('todos', function (newTodos) {
    $scope.todoCount = newTodos.length;
});
```
<br>

> [!WARNING]
> * **중첩 객체 변경은 감지하지 않음**  
> * 완전한 깊은 변경 감지가 필요하면 `$watch(..., true)` 사용
> * primitive 값 감시는 `$watch`가 더 명확