## 프로젝트 목적 및 구성

Workshop이나 Hackathon을 위한 단기 api키 발급용 proxy server

- PostgreSQL DB (Entity Framework) - Azure PostgreSQL flexible
- Playground Frontend (ViteTS + React) - Static Web App
- Management WebApp (Blazor) - Container Apps
- API Proxy (ASPNET Core) - Container Apps

## 서비스 이용 시나리오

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

## 프로젝트 실행 방법

Management App이 Azure Deploy를 상정하고 만들었기 때문에 Azure 환경 아니면 실행 불가능

Windows의 경우 bicep에 sh 실행 오류가 있을 수 있어 dev continer를 이용하면 쉬움

- Docker Linux Container 실행
- VSCode에서 Dev Container Extension 다운로드
- Ctrl+Shift+P 이후 Dev Container: Open folder… 액션 실행
- main.bicep - resource resourceGroup name에 -rg 제거
- [https://microsoft.github.io/azure-openai-service-proxy/deployment/](https://microsoft.github.io/azure-openai-service-proxy/deployment/)

## API Key 제한사항

time-limited API key and endpoint

api key 형식: event-id@shared-code/email-address

## Admin Page

- Home
- Resource
- Event
- Metric

UI Library (Metric 포함) [https://mudblazor.com/](https://mudblazor.com/)