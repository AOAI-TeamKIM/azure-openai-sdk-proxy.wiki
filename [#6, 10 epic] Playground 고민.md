# Playground

## 개요
- epic
  - ==[Playground] Playground page #6== https://github.com/aliencube/azure-openai-sdk-proxy/issues/6
  - ==[Playground] Playground auth with GitHub #10== https://github.com/aliencube/azure-openai-sdk-proxy/issues/10
    - https://learn.microsoft.com/en-us/azure/container-apps/authentication
    - https://learn.microsoft.com/en-us/azure/container-apps/authentication-github
    - https://hajekj.net/2020/05/01/running-easyauth-locally/
    - https://alanta.nl/posts/2024/02/dev-proxy-for-easy-auth-on-container-apps
    - https://github.com/alanta/EasyAuthDevProxy
    - https://johnnyreilly.com/azure-container-apps-easy-auth-and-dotnet-authentication
- 위 깃허브 인증 관련 링크의 요약문
  - 태영 첨언 : ==적은 코드로 깃헙 인증을 연동할 수 있음. 다만, 로컬에서 테스트하기 위해서는 ngrok 등 여러가지 도구 중 택하여 적용할 수 있음.==
```ChatGPT generated
Azure Container Apps 인증:
Azure Container Apps는 다양한 인증 제공자(Microsoft Entra ID, Google, GitHub 등)와 통합된 ==내장 인증 및 권한 부여 기능(일명 "Easy Auth")을 제공합니다. 이 기능은 많은 코딩 없이도 애플리케이션을 안전하게 보호할 수 있게 해줍니다.== 인증 미들웨어는 애플리케이션 코드와 분리된 사이드카 컨테이너로 운영되며, 클라이언트 지향 또는 서버 지향 인증 흐름을 지원합니다 (MS Learn) (MS Learn).

Azure Container Apps에서 GitHub 인증 설정:
이 가이드는 Azure Container Apps에서 GitHub을 인증 제공자로 설정하는 방법을 설명합니다. 여기에는 GitHub에서 애플리케이션을 등록하고, 필요한 클라이언트 비밀키를 구성하며, Azure 포털에서 인증 설정을 조정하는 과정이 포함됩니다. 이를 통해 사용자는 GitHub 자격 증명을 사용하여 컨테이너 앱에 로그인할 수 있습니다​ (MS Learn).

EasyAuth를 로컬에서 실행하기:
EasyAuth는 Azure 인프라에 의존하기 때문에 로컬에서 실행하기가 어렵습니다. 이 기사에서는 ==ngrok과 같은 도구를 사용하거나 로컬 개발 환경을 Azure의 EasyAuth 동작을 모방하도록 구성하여 EasyAuth를 로컬에서 시뮬레이션하는 방법을== 다룹니다. 이를 통해 개발자는 Azure에 배포하기 전에 인증 흐름을 로컬에서 테스트할 수 있습니다​ (MS Learn).

Azure Container Apps의 Easy Auth를 위한 개발 프록시:
이 기사에서는 Azure Container Apps의 EasyAuth 기능을 위한 개발 프록시에 대해 설명합니다. 이 프록시는 ==EasyAuth의 특정 제한 사항을 로컬 개발 중에 해결할 수 있도록 도와주며,== 인증 요청을 처리하고 올바른 Azure 엔드포인트로 전달하여 인증 흐름의 테스트와 디버깅을 쉽게 할 수 있습니다 (MS Learn).

EasyAuthDevProxy GitHub 리포지토리:
이 GitHub 리포지토리는 EasyAuth 개발 프록시의 소스 코드를 제공합니다. 로컬에서 프록시를 설정하고, Azure Container App과 구성하며, 개발 중에 인증 흐름을 처리하는 방법에 대한 지침이 포함되어 있습니다. 이 도구는 Azure 인증 기능을 로컬 환경에서 테스트해야 하는 개발자에게 유용합니다 (MS Learn).

Azure Container Apps Easy Auth 및 .NET 인증:
이 블로그 게시물은 .NET을 사용하여 Azure Container Apps에서 인증을 구현하는 방법을 다룹니다. EasyAuth와 .NET 애플리케이션의 통합, 토큰 처리 및 API 보안에 대한 설명이 포함되어 있으며, .NET 기반 컨테이너 앱에서 안전한 인증을 구현하려는 개발자를 위한 코드 예제도 제공됩니다​ (MS Learn).
```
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
- 중복과 재사용성 : ==다시 쓸 수 있는건 컴포넌트화==
  - 공통분모를 찾아 재사용 가능한 단위로 나눈다
  - 주변 HTML 문맥에 크게 의존적이지 않게 나눈다 (이를테면 ul일수도 el일수도)
  - 중복제거와 관련해서, 같은 모습의 두 코드가 같은 이유로 수정되면 그 코드는 중복임. 그러나 같은 모습의 코드라도 다른 이유로 수정되면 중복이 아님.
    - 컴포넌트 내부에 if문이 들어갈 것 같으면 분리하자
    - 컴포넌트 내부가 다르면 속성으로 전달하자 (결합도, 의존성 이슈 해소가능)
- 복잡성 : ==너무 복잡하지 않게 관리==
  - 아래 그림처럼 탭, 검색, 페이징 컴포넌트중 컨텐츠를 처리할 책임은 '컨텐츠' 컴포넌트로 분리한다. 그렇지 않으면 한 컴포넌트에 역할이 과중되고, 결합도가 높아짐.
  - ==로직은 백단에서 처리, 이를테면 특정 값에 따라 배경색을 분기한다면 해당 분기는 백엔드에 위치함. 색상값을 프론트로 전달해서 화면에 표현만 해주기.==
  ![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*Ic1FUFIPYqW-NpxRmHzX0Q.png)
- 렌더링 퍼포먼스
  - 독립적으로 렌더링될 수 있도록 컴포넌트를 분리
  - 변경시 서로 영향을 주지 않는다면 다른 컴포넌트로 분리

### 컴포넌트 분리
- **헤더** : 상단영역 
- **분할페이지** - 좌측 설정영역
  - 배포모델 콤보박스
  - Create new deployment
  - 탭 선택시
  - 목록을 보여주고
    - System Message 탭 목록은
      - ==**시스템 메시지 라벨** : 반복가능==
      - **시스템 메시지 내용**
      - ==**시스템 메시지 정보**==
    - Parameters 목록은
      - **슬라이더 라벨** : 반복가능
      - **슬라이더**
      - **슬라이더 값 박스**
      - **슬라이더 정보**
- **분할페이지** - 우측 채팅영역
  - **채팅창** : 브라우저창 조절시 렌더링, 한번 만들어지면 다시 렌더링할 일이 거의 없음
  - ==**채팅말풍선** : 브라우저창 조절시 렌더링==
  - ==**채팅내용_{형식}**== : 멀티모달 지원한다면 채팅내용_텍스트, 채팅내용_이미지, 채팅내용_음성 등으로, 사용자입력을 받아 전파함 (사용자 입력 처리) / 백단에서 받은 시스템 답변을 전파함 (주기적인 렌더링) : 다만 텍스트 기준으로 구현후 확대하자
  - **채팅내용\_{형식}\_시스템메시지** : 백단에서 받은 시스템메시지를 출력함, 사용자 입력에 따라 글자수 제한등을 다시 렌더링해보여줌 (렌더링 많음)

## 작업정의

- ==프론트/백엔드간 주고받을 데이터모델, API 명세를 먼저 정의해야함==
  - 그래야 그 다음에 프론트/백엔드가 병렬로 진행이 가능할것 같다

- ==깃허브 인증은 나중에 해도 됨==

