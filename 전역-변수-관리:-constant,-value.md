# constant, value
AngularJS에서 서비스는 여러 종류가 있습니다.  
서비스는 항시 **Singleton** 이며, 하나의 Instance만 존재합니다.  

AngularJS에서 전역 변수를 관리하기 위한 서비스는 대표적으로 두 종류가 있습니다.  
`constant`와 `value`인데, 둘 다 "DI(Dependency Injection)로 주입해서 어디서든 쓰는 데이터"를 등록하는 방법입니다.  
컨트롤러/서비스/디렉티브 등에서 주입해서 쓰지만, "언제/어디까지 안전하게 쓸 수 있는지"와 "변경 가능성"에서 차이가 납니다.
<br>

## 1. `constant`
이름 그대로 **고정 설정값**을 표현할 때 자주 사용합니다.  
가장 큰 특징은 AngularJS 애플리케이션이 시작되는 **구성(Configuration) 단계**에서도 주입할 수 있다는 점입니다.  
* 등록한 값을 **서비스처럼 주입해서 사용**
* 관례적으로 **변하지 않는 설정값**(버전, 고정 키, 환경 식별자 등)에 잘 맞음  
> [!NOTE]
> `constant`는 "불변(immutable)을 강제"하는 기능은 아닙니다.  
> 특히 객체를 넣으면 프로퍼티 변경이 가능하며, "상수로 쓰려는 의도/관례"에 가깝습니다.  

예시:
``` javascript
app.constant('API_BASE_URL', 'https://api.example.com');

app.config(function(API_BASE_URL) {
    // config 단계에서도 사용 가능
    console.log('base:', API_BASE_URL); // 'base:https://api.example.com'
});
```
<br>

## 2. `value`
애플리케이션이 동작하는 동안 사용될 **값**을 정의합니다.  
구성 단계가 끝나고 앱이 실행되는 **런타임(Runtime) 단계**부터 사용할 수 있습니다.  
* `constant`처럼 주입해서 사용
* **문자열/숫자/객체/함수 등 어떤 타입이든** 가능  

예시:
``` javascript
app.value('apiBaseUrl', 'https://api.example.com');

app.controller('MainCtrl', function(apiBaseUrl) {
    console.log(apiBaseUrl); // 'https://api.example.com'
});
```
``` javascript
// 객체 예시
app.value('appOptions', { pageSize: 20 });
// 런타임에서 "바뀌는 값"을 다루는 흔한 패턴(객체 프로퍼티 수정)
app.run(function(appOptions) {
    appOptions.pageSize = 50;
});
```
<br>

## 차이점
### 1) config 단계 주입 가능 여부
* `constant`: ✅ 가능
  * `app.config(...)`뿐 아니라 <b>provider의 생성자(설정 단계)</b>에서도 주입 가능
* `value`: ❌ 불가능 (주로 컨트롤러/서비스/run 단계에서 사용)
<br>

### 2) "상수"로서의 성격 (의도/관례)
* `constant`: "변하지 않는 값"을 표현하는 **의도가 강함** (하지만 불변 강제는 아님)
* `value`: 런타임에서 바뀔 수 있는 값/상태를 담기 쉬움  
> [!NOTE]
> `constant/value` 모두 "객체"를 넣으면 자바스크립트 특성상 객체의 프로퍼티는 수정될 수 있습니다.  
> 다만 팀 코드 관례/의도로 "고정값"을 표현하고 싶다면 `constant`를 고르는 편이 읽기 좋습니다.  
> 객체가 수정되는 것을 방지하려면 `Object.freeze()` 메소드를 사용합니다.  

`Object.freeze()` 예시:
``` javascript
app.constant('APP_OPTIONS', Object.freeze({ pageSize: 20, theme: 'light' }));
```
<br>

### 3) 오버라이드/데코레이터 가능 여부
* `constant`: ❌ 불가능 (decorator로 감쌀 수 없음)
* `value`: ✅ 가능 (테스트/로깅/래핑 등에서 유용)
<br>

### 4) 사용 추천 상황
* `constant`가 좋은 경우
  * 라우팅 설정, 인터셉터 설정 등 **config 단계에서 필요**
  * 앱 버전, 고정된 토큰 키 이름, 고정된 API base url 같은 "변하지 않는 설정"
* `value`가 좋은 경우
  * 런타임에서 바뀔 수 있는 옵션(보통 객체 프로퍼티를 수정하는 방식)
  * 테스트에서 손쉽게 값을 갈아끼우는 패턴(예: decorator/override)을 쓰고 싶을 때
<br>

***

## 비슷한 개념의 서비스들: service / factory / provider
`constant/value`는 "값 등록"에 가깝고, `service/factory/provider`는 **동작(로직)을 가진 싱글턴(sigleton)을 만드는 방식**입니다.  
<br>

### factory
* **함수가 리턴하는 객체/함수**가 곧 주입되는 값이 됩니다.
* 로직 + 상태를 함께 묶기 좋은 방법입니다.
``` javascript
app.factory('Auth', function($http, API_BASE_URL) {
    return {
        login(credentials) {
            return $http.post(API_BASE_URL + '/login', credentials);
        }
    }
});
```
<br>

### service
* **생성자 함수**를 주면 AngularJS가 `new`로 인스턴스를 만들어 주입합니다.
* 클래스처럼 보이게 쓰고 싶을 때 좋은 방법입니다.
``` javascript
app.service('Counter', function() {
    this.count = 0;
    this.inc = function() { this.count += 1; };
});
```
<br>

### provider
* config 단계에서 **설정 값을 받아서**, 런타임 서비스 생성 방식을 결정할 수 있습니다.
* "설정 가능한 서비스"가 필요할 때 가장 강력합니다.
``` javascript
app.provider('Logger', function() {
    var enabled = true;

    this.setEnabled = function(v) { enabled = v; };

    this.$get = function() {
        return {
            log(msg) {
                if (enabled) {
                    console.log(msg);
                }
            }
        };
    };
})
.config(function(LoggerProvider) {
    LoggerProvider.setEnabled(false);
});
```
