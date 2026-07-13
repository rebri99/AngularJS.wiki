# 🛠️ 자바스크립트 사용자 정의 스니펫(템플릿) 만들기
## 1단계: 스니펫 설정 파일 열기
1. 에디터 상단 메뉴에서 **File > Preferences > Configure User Snippets** (또는 `단축키 Ctrl + Shift + P`를 누르고 `Snippets` 입력)를 선택합니다.

2. 언어 목록이 나오면 `javascript` 또는 `javascriptreact`(React용)를 선택합니다.

3. `javascript.json` 파일이 열립니다.

<br>

## 2단계: 템플릿 작성하기 (javascript.json)
JSON 형식으로 원하는 단축어(`prefix`)와 생성될 코드 내용(`body`)을 정의합니다. 파일 안에 아래 예시를 참고하여 추가해 보세요.
```json
{
  "Create Async Function": {
    "prefix": "afn",
    "body": [
      "const ${1:functionName} = async (${2:params}) => {",
      "\ttry {",
      "\t\t$0",
      "\t} catch (error) {",
      "\t\tconsole.error('Error in ${1:functionName}:', error);",
      "\t}",
      "};"
    ],
    "description": "try-catch 블록이 포함된 비동기 화살표 함수 템플릿"
  }
}
```

## 💡 작성 팁 (플레이스홀더 활용)
* `prefix`: `Ctrl + Space`를 발동시킬 트리거 단축어입니다. 위 설정대로라면 에디터에 `afn`을 치고 `Ctrl + Space`를 누르면 작동합니다. `[]`를 사용하면 여러 개를 지정할 수 있습니다.

* `${1:functionName}`: 템플릿이 생성된 후 커서가 처음 위치할 곳입니다. 이름을 수정하면 다른 곳의 `${1:...}`도 동시에 바뀝니다.

* `$0`: 수정을 모두 마치고 `Tab`을 눌렀을 때 커서가 최종적으로 위치할 자리를 뜻합니다.

* `\t`: 탭(들여쓰기)을 의미합니다.

<br>

# 🔒 코드 개선점 및 매커니즘 팁
**자동 완성 우선순위 팁**: 가끔 `Ctrl + Space`를 눌렀을 때 내가 만든 스니펫이 다른 기본 자동 완성(상수, 변수 등)에 밀려 아래쪽에 나타날 수 있습니다. 에디터 설정(`Ctrl + ,`)에서 `Snippet Suggestions` 검색 후 값을 `top`으로 변경하시면, 내가 만든 템플릿이 항상 최상단에 노출되어 생산성이 훨씬 높아집니다.

**오류 방지 (이스케이프)**: `body` 내용 중에 큰따옴표(`"`)를 사용해야 한다면 문법 오류가 나지 않도록 반드시 백슬래시(`\"`)로 이스케이프 처리를 해주어야 안전합니다.

<br>

***

<br>

# AngularJS 코드 스니펫
최상단 레벨의 `{}`는 생략했습니다.

## AngularJS Controller
```json
    "Create Angular Controller": {
        "prefix": ["angular controller", "controller"],
        "body": [
            "'use strict';",
            "",
            "const ${2:controllerVarName}Ctrl = '${3:ControllerClassName}Ctrl';",
            "",
            "/**",
            " * ${1:ControllerDescription}",
            " *",
            " * @author hskim",
            " * @since ${CURRENT_YEAR}. ${CURRENT_MONTH}. ${CURRENT_DATE}.",
            " */",
            "app.controller(${2:controllerVarName}Ctrl, [",
            "    '\\$scope',",
            "    '\\$rootScope',",
            "    function (",
            "        \\$scope,",
            "        \\$rootScope",
            "    ) {",
            "        console.log('Here is', ${2:controllerVarName}Ctrl, 'at', new Date());",
            "",
            "        // Scope Field",
            "        \\$scope.fields = {};",
            "",
            "        /**",
            "         * 초기 실행 함수 (ON-INIT)",
            "         *",
            "         * @author hskim",
            "         * @since ${CURRENT_YEAR}. ${CURRENT_MONTH}. ${CURRENT_DATE}.",
            "         */",
            "        function initialize() {",
            "            // 초기 조회 함수",
            "        }",
            "        initialize();",
            "    }",
            "]);"
        ],
        "description": "AngularJS Controller 기본 구조 템플릿"
    }
```

## AngularJS Factory
```json
    "Create Angular Factory": {
        "prefix": ["angular factory", "factory"],
        "body": [
            "'use strict';",
            "",
            "/**",
            " * ${1:FactoryDescription}",
            " *",
            " * @author hskim",
            " * @since ${CURRENT_YEAR}. ${CURRENT_MONTH}. ${CURRENT_DATE}.",
            " */",
            "class ${2:FactoryName}Factory {",
            "    /**",
            "     * ${2:FactoryName}Factory 인스턴스 생성 함수 반환",
            "     *",
            "     * @returns {Function} 생성된 팩토리 함수",
            "     *",
            "     * @author hskim",
            "     * @since ${CURRENT_YEAR}. ${CURRENT_MONTH}. ${CURRENT_DATE}.",
            "     */",
            "    static getInstance() {",
            "        return function(ApiManager) {",
            "            // API 호출 실패 시 공통 오류 처리에 전달할 메시지",
            "            const ERROR_MSG = {",
            "                ${3:methodName}: '${4:errorMessage}'",
            "            };",
            "",
            "            return {",
            "                // ${5:MethodDescription}",
            "                ${3:methodName}: function(\\$scope, fnInit, fnSessionExpired, fnSuccess, fnError, fnFinally) {",
            "                    if (fnInit) {",
            "                        fnInit.call(\\$scope);",
            "                    }",
            "",
            "                    const reqParams = {",
            "                        param1: '${6:param1Value}',",
            "                        param2: '${7:param2Value}',",
            "                        param3: '${8:param3Value}'",
            "                    };",
            "",
            "                    ApiManager.${9|get,post,patch,delete,upload|}(",
            "                        reqParams,",
            "                        function(response) {",
            "                            CommonFactory.onSuccess(\\$scope, response, ERROR_MSG['${3:methodName}'], fnSuccess);",
            "                        },",
            "                        function(response) {",
            "                            CommonFactory.onError(\\$scope, response, ERROR_MSG['${3:methodName}'], fnSessionExpired, fnError);",
            "                        }",
            "                    ).\\$promise.finally(function() {",
            "                        if (fnFinally) {",
            "                            fnFinally.call(\\$scope);",
            "                        }",
            "                    });",
            "                }",
            "            };",
            "        };",
            "    }",
            "}",
            "",
            "app.factory('${2:FactoryName}Factory', ['ApiManager', ${2:FactoryName}Factory.getInstance()]);"
        ],
        "description": "AngularJS Factory 기본 구조 템플릿"
    },
```