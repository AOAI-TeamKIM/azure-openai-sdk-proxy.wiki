# 프로젝트 목적 및 구성
[https://microsoft.github.io/azure-openai-service-proxy/](https://microsoft.github.io/azure-openai-service-proxy/)

Workshop이나 Hackathon을 위한 단기 api키 발급용 proxy server

- PostgreSQL DB (Entity Framework) - Azure PostgreSQL flexible
- Playground Frontend (ViteTS + React) - Static Web App
- Management WebApp (Blazor) - Container Apps
- API Proxy (ASPNET Core) - Container Apps

# 서비스 이용 시나리오

[App Manager]

- Entra group에 등록되어 있는 MS 계정으로 management app 로그인
- Resource Tab에 Azure OpenAI resource 엔드포인트, 모델명 및 키 등록
    - Azure OpenAI resource 탭 진입
    - 우측 nav에 model deployment 클릭
    - OpenAI 스튜디오 진입 후 모델 등록, 모델명 가져오기
- 이벤트 탭에서 이벤트 정보 및 resource 선택 후 등록
- 생성된 공유 링크 이벤트 참가자에게 배포

[이벤트 참가자]-1 주차 AOAI Playground와 동일

- 공유 링크 진입, Github 로그인 후 API Endpoint 및 Key 생성
    - 이 때 배포되는 API Key는 Proxy 서버에서 생성된 것
- Playground 및 각종 앱에 사용함
- 기한이 지날 경우 API Key는 자동으로 Expire됨

# 프로젝트 실행 방법

Management App이 Azure Deploy를 상정하고 만들었기 때문에 Azure 환경 아니면 실행 불가능

Windows의 경우 bicep에 sh 실행 오류가 있을 수 있어 dev continer를 이용하면 쉬움

- Docker Linux Container 실행
- VSCode에서 Dev Container Extension 다운로드
- Ctrl+Shift+P 이후 Dev Container: Open folder… 액션 실행
- main.bicep - resource resourceGroup name에 -rg 제거
- [https://microsoft.github.io/azure-openai-service-proxy/deployment/](https://microsoft.github.io/azure-openai-service-proxy/deployment/)

# Issue 별 정리

## DB

 Azure PostgreSQL Flexible을 이용하며 Entity Framework로 작성됨. Service Default에 Extension 형태로 존재하며 각 App builder에서 service에 DBConnection을 추가하여 사용함.

## Admin Page

### Page 구성요소

- Home - 안내문
- Resource - Azure OpenAI Endpoint 및 Key 데이터 CRUD
- Event - Event 등록 시 Proxy에서 개별 API Key 발급, Event Data CRUD
- Metric - OpenAI 사용량 출력

### Service

- AuthService - 각 서비스에서 현재 접속한 계정의 Entra ID 및 Email 주소 제공

```csharp
// 해당 코드로 앱 진입 시 MS 계정 로그인 강제함
// Microsoft Entra Group에 존재하지 않을 경우 로그인 불가
builder.Services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddMicrosoftIdentityWebApp(builder.Configuration.GetSection("AzureAd"));

builder.Services.AddRazorPages()
    .AddMicrosoftIdentityUI();
```

- EventService - Event 관련 DB Handling
- MetricService - Metric 관련 DB Handling
- ModelService - Resource 관련 DB Handling

### 개선 방향성

- Metric visualization
- Azure resource group 연동 OpenAI instance 및 모델명 출력
- Microsoft Entra id 외 다른 인증 수단

### etc

UI Library (Metric 포함) [https://mudblazor.com/](https://mudblazor.com/)

## Backend

### API Key 제한사항

time-limited API key and endpoint

api key 형식: event-id@shared-code/email-address