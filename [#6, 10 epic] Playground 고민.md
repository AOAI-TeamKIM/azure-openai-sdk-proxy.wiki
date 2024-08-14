# Playground

## 개요
- epic
  - [Playground] Playground page #6 https://github.com/aliencube/azure-openai-sdk-proxy/issues/6
  - [Playground] Playground auth with GitHub #10 https://github.com/aliencube/azure-openai-sdk-proxy/issues/10
    - https://learn.microsoft.com/en-us/azure/container-apps/authentication
    - https://learn.microsoft.com/en-us/azure/container-apps/authentication-github
    - https://hajekj.net/2020/05/01/running-easyauth-locally/
    - https://alanta.nl/posts/2024/02/dev-proxy-for-easy-auth-on-container-apps
    - https://github.com/alanta/EasyAuthDevProxy
    - https://johnnyreilly.com/azure-container-apps-easy-auth-and-dotnet-authentication
- story
  - [Playground] Event selection #178 https://github.com/aliencube/azure-openai-sdk-proxy/issues/178
    - [OpenAPI] Add endpoint for list of events #179
    - [Backend API] Implement endpoint for list of events #180
    - [Playground] Component - list of events #181
    - [Playground] Component - list of events - page redirection #182
  - https://github.com/aliencube/azure-openai-sdk-proxy/issues/173
    - [OpenAPI] Add endpoint for list of deployment models #169
    - [Backend API] Implement endpoint for list of deployment models #170
    - [Playground] Component - button to display a given input #171
    - [Playground] Component - list of deployment models #172

## 화면 컴포넌트 분할

### 기준
- 중복과 재사용성
  - 공통분모를 찾아 재사용 가능한 단위로 나눈다
  - 주변 HTML 문맥에 크게 의존적이지 않게 나눈다 (이를테면 ul일수도 el일수도)
  - 중복제거와 관련해서, 같은 모습의 두 코드가 같은 이유로 수정되면 그 코드는 중복임. 그러나 같은 모습의 코드라도 다른 이유로 수정되면 중복이 아님.
    - 컴포넌트 내부에 if문이 들어갈 것 같으면 분리하자
    - 컴포넌트 내부가 다르면 속성으로 전달하자 (결합도, 의존성 이슈 해소가능)
- 복잡성
  - 아래 그림처럼 탭, 검색, 페이징 컴포넌트중 컨텐츠를 처리할 책임은 '컨텐츠' 컴포넌트로 분리한다. 그렇지 않으면 한 컴포넌트에 역할이 과중되고, 결합도가 높아짐.
  - ==로직은 백단에서 처리, 이를테면 특정 값에 따라 배경색을 분기한다면 해당 분기는 백엔드에 위치함. 색상값을 프론트로 전달해서 화면에 표현만 해주기.==
![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*Ic1FUFIPYqW-NpxRmHzX0Q.png)
- 렌더링 퍼포먼스
  - 독립적으로 렌더링될 수 있도록 컴포넌트를 분리
  - 변경시 서로 영향을 주지 않는다면 다른 컴포넌트로 분리

### 컴포넌트 분리



## 건의,질문
- 프론트/백엔드간 주고받을 데이터모델, API 명세를 먼저 정의해야함
- 그래야 그 다음에 프론트/백엔드가 병렬로 진행이 가능할것 같다