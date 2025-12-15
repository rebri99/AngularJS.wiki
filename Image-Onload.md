# Image Onload Directive
![Version](https://img.shields.io/badge/AngularJS-1.5.5-blue)  

이미지가 <b>완전히 로딩된 시점(load event)</b>을 감지하여 필요한 정보를 전달해주는 AngularJS Directive 입니다.
<br>
<br>
## 개요
AngularJS에는 이미지 로딩 완료를 직접 감지하는 기능이 없습니다.  
이미지는 비동기로 불러오므로, 로딩이 끝났는지 확인하려면 `load` 이벤트를 활용해야 합니다.

이 Directive는 이미지가 <b>화면에 표시된 실제 크기(clientWidth)</b>와 **원본 이미지 크기(naturalWidth)** 등을 전달해주도록 만들어졌습니다.
<br>
<br>
## 구현 설명
AngularJS 모듈 이름이 `app`이라고 가정하고, Directive를 다음과 같이 정의합니다.

이미지가 로드되면 `updateInfo()`가 실행되고, 이미지 크기 정보를 부모 스코프의 함수에 넘겨줍니다.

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
> [!IMPORTANT]
> `scope.onLoaded({ info: info })`의 **info**는 HTML에서 넘겨주는 파라미터명과 동일해야 합니다.

### Directive 옵션 요약
<details>
<summary>펼쳐보기</summary>

> #### ✔️ **restrict**  
> Directive를 어떤 형식으로 사용할지 결정합니다.
> - `'A'` - attribute (가장 일반적인 형태)  
> - `'E'` - element  
> - `'C'` - class  
> - `'M'` - comment  
> - `'AEC'` - attribute / element / class

> #### ✔️ **scope**
> Directive에서 사용할 변수를 어떤 방식으로 부모와 연결할지 설정합니다.
> - `'@'` - 문자열 바인딩
> - `'='` - 양방향 데이터 바인딩(객체 포함)
> - `'&'` - 부모 스코프의 함수/표현식을 호출하는 콜백 바인딩

> #### ✔️ **link**
> Directive가 DOM에 연결(linking)될 때 실행되는 함수입니다. 즉, directive가 HTML 요소에 실제로 "적용되는 시점"에 호출됩니다.  
> 이 안에서 **이벤트 등록, DOM 조작, Watch 등록** 등을 합니다.  
> 매개변수 종류: `link: function(scope, element, attrs, ctrl, transcludeFn) {...}`
> - `'scope'` - directive의 isolate scope 또는 inherited scope
> - `'element'` - jQuery Lite(또는 jQuery)로 감싼 DOM 요소
> - `'attrs'` - directive의 attribute 값들
> - `'ctrl'` - require 옵션으로 가져온 controller 인스턴스
> - `'transcludeFn'` - transclusion이 있을 때 제공되는 함수
</details>
<br>

## 사용 방법
### 1) Controller에서 콜백 함수 만들기
Directive가 넘겨준 `info` 데이터를 받기 위한 함수를 만듭니다.
``` javascript
$scope.onImageLoaded = function(info) {
    // info에는 화면 표시 크기(clientWidth)와 원본 크기(naturalWidth)가 들어있음
    $scope.ocrImageInfo = info;
};
```
> [!TIP]
> 여기서 사용하는 매개변수 이름(`info`)은 Directive에서 넘겨주는 이름과 다르게 작성해도 됩니다.
<br>

### 2) HTML에 Directive 적용
이미지를 보여주는 `<img>` 태그에 `image-onload` 속성을 추가합니다.
``` html
<img id="ocr-img" ng-if="docMetadata.id"
    ng-src="docs/{{docMetadata.id}}/{{currentPage}}/image{{ isBbox ? '?isBbox=' + 'bbox' : '' }}"
    image-onload="onImageLoaded(info)" />
```
이제 이미지를 불러오면 자동으로 `onImageLoaded()`가 실행됩니다.
<br>
<br>

## 추가 예시: 이미지 위에 BBox(Rectangle) 그리기
단순히 "이미지 로드 완료 감지"만 필요하다면 위 단계까지로 충분합니다.  
하지만 여기서는 이미지 위에 <b>bbox(사각형 영역)</b>을 그려야 하므로, 이미지 정보와 bbox 데이터를 조합해 좌표를 계산합니다.

### bbox 스타일 계산 함수
``` javascript
function boxStyle() {
    var info = $scope.ocrImageInfo;
    if (!info || !info.naturalWidth || !info.naturalHeight) {
        return;
    }

    var boardW = info.clientWidth;
    var boardH = info.clientHeight;
    var natW   = info.naturalWidth;
    var natH   = info.naturalHeight;

    // 이미지가 어떻게 화면에 맞춰졌는지 계산
    var scale = Math.max(boardW / natW, boardH / natH);
    var dispW = natW * scale;
    var dispH = natH * scale;

    var offsetX = (boardW - dispW) / 2;
    var offsetY = (boardH - dispH) / 2;

    ($scope.ocrItems.objects || []).forEach(function(item) {
        if (!item.bbox || item.bbox.length < 4) {
            item._style = {};
            return;
        }

        var x1 = item.bbox[0], y1 = item.bbox[1], x2 = item.bbox[2], y2 = item.bbox[3];

        var left   = offsetX + x1 * scale;
        var width  = (x2 - x1) * scale;
        var top    = offsetY + y1 * scale;
        var height = (y2 - y1) * scale;

        item._style = {
            left:   left   + 'px',
            top:    top    + 'px',
            width:  width  + 'px',
            height: height + 'px'
        };
    });
};
```

### bbox 계산을 실행하는 래퍼 함수
``` javascript
function boxStyleIfReady() {
    // 이미지 정보나 ocrItems가 아직 없으면 계산 안함
    if (!$scope.ocrImageInfo ||
        !$scope.ocrItems ||
        !$scope.ocrItems.objects ||
        !$scope.ocrItems.objects.length) {
        return;
    }

    // bbox 스타일 계산
    boxStyle();
    // 스타일 계산이 끝난 시점에 bbox 표시
    $scope.isBboxVisible = true;
};
```

### Watch 등록
이미지 정보 또는 bbox 데이터가 바뀌면 자동으로 다시 계산되도록 합니다.
``` javascript
// 1) 이미지가 변경되어 로딩이 끝나면 bbox 재계산
$scope.$watch('ocrImageInfo', function(newVal) {
    if (newVal) {
        boxStyleIfReady();
    }
}, true);

// 2) bbox 데이터(ocrItems.objects)가 변경되면 재계산
//    (예: 서버에서 새로 받아왔거나, 페이지 전환 등)
$scope.$watchCollection('ocrItems.objects', function(newVal) {
    if (newVal) {
        boxStyleIfReady();
    }
});
```