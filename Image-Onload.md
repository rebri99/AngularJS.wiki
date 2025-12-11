# Image onload Directive
![Version](https://img.shields.io/badge/AngularJS-1.5.5-blue)  
Image onload를 감지하는 Directive 입니다.

## 개요
개발을 진행하던 중 AngularJS의 기본 기능으로는 이미지 파일의 비동기적 호출을 감지할 방법이 없다는 것을 깨닫고 만들게 된 Directive 입니다.

## 구현
angular.module 이름을 `app`이라고 가정합니다.

여기서는 이미지가 로딩되면 이미지 파일의 화면상 크기(clientWidth), 원본 크기(naturalWidth)를 가져오게 했습니다.

Directive에서는 요소의 크기만 받고 나머지 구현은 `scope: { onLoaded: '&imageOnload' }`로 입력받은 함수에 위임합니다.
``` javascript
app.directive('imageOnload', [function() {
    return {
        // HTML 태그의 속성으로 사용
        restrict: 'A',
        scope: {
            // image-onload="onImageLoaded(info)" 와 매핑
            onLoaded: '&imageOnload'
        },
        link: function(scope, element, attrs) {

            function updateInfo() {
                var img = element[0];

                // 아직 로딩 전이면 naturalWidth/Height가 0
                if (!img.naturalWidth || !img.naturalHeight) {
                    return;
                }

                var info = {
                    clientWidth:  img.clientWidth,
                    clientHeight: img.clientHeight,
                    naturalWidth: img.naturalWidth,
                    naturalHeight: img.naturalHeight
                };

                // $digest 사이클
                scope.$applyAsync(function() {
                    // 부모(컨트롤러) scope에 정의된 함수 호출
                    // onImageLoaded(info)
                    scope.onLoaded({ info: info });
                });
            }

            // 이미지 완전 로드 시
            element.on('load', updateInfo);

            scope.$on('$destroy', function() {
                element.off('load', updateInfo);
            });
        }
    };
}]);
```

<details>
<summary>Directive 옵션</summary>

### Directive 옵션
> ##### ✔️ **restrict**  
> directive를 어떤 식으로 사용할지 정하는 옵션입니다.
> - 'A' - only matches attribute name  
> - 'E' - only matches element name  
> - 'C' - only matches class name  
> - 'M' - only matches comment  
> - 'AEC' - matches either attribute or element or class name

> ##### ✔️ **scope**
> directive의 isolate scope에 변수를 바인딩하는 방법을 지정하는 옵션입니다.
> - '@' - 문자열 바인딩
> - '=' - 양방향 데이터 바인딩(객체 포함)
> - '&' - 부모 스코프의 함수/표현식을 실행하는 콜백 바인딩

> ##### ✔️ **link**
> directive가 DOM에 연결(linking)될 때 실행되는 함수입니다. 즉, directive가 HTML 요소에 실제로 "적용되는 시점"에 호출됩니다.  
> 매개변수: `link: function(scope, element, attrs, ctrl, transcludeFn) {...}`
> - 'scope' - directive의 isolate scope 또는 inherited scope
> - 'element' - jQuery Lite(또는 jQuery)로 감싼 DOM 요소
> - 'attrs' - directive의 attribute 값들
> - 'ctrl' - require 옵션으로 가져온 controller 인스턴스
> - 'transcludeFn' - transclusion이 있을 때 제공되는 함수
</details>

