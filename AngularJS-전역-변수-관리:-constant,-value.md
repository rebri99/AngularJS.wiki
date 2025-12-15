# constant, value
AngularJS에서 서비스는 여러 종류가 있습니다.  
서비스는 항시 **Singleton** 이며, 하나의 Instance만 존재합니다.  

AngularJS에서 전역 변수를 관리하기 위한 서비스는 대표적으로 두 종류가 있습니다.
`constant`와 `value`인데, 둘 다 "DI(Dependency Injection)로 주입해서 어디서든 쓰는 설정/데이터"를 등록하는 방법입니다.  
<br>

## 1) `constant`
