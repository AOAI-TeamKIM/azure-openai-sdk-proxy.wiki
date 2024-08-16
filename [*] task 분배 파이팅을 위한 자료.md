# 분배 파이팅

> **분배의 기준은**
>
> 1) 누가해도 잘 할거라고 서로 믿고, 필요하면 서로 돕자
> 2) 재밌는 이슈는 많다, 만약 없다면, 제안해서 새로 만들자! 다만, 점진적으로 하자. 작게 시작하고 크게 키우자.



## Task 목록 (우선순위를 고려해서 목록화함)

- **OpenAPI** : 3건 / API를 정의해야 프론트, 백엔드 개발을 병렬로 할 수 있음. 객체지향을 고려해서 이른바 확장에는 열려있고 변경에는 닫혀있는 설계하는 단계. 우리 프로젝트의 첫 단추를 꿰는 과정. 마침 팀 수와 태스크 건수도 동일함.
  - story [Issues · aliencube/azure-openai-sdk-proxy (github.com)](https://github.com/aliencube/azure-openai-sdk-proxy/issues/183)
    - [\[Backend API\] OpenAPI doc linting · Issue #20 · aliencube/azure-openai-sdk-proxy (github.com)](https://github.com/aliencube/azure-openai-sdk-proxy/issues/20)
    - [\[Chat Completions\] Request payload definition · Issue #21 · aliencube/azure-openai-sdk-proxy (github.com)](https://github.com/aliencube/azure-openai-sdk-proxy/issues/21)
    - [\[Chat Completions\] Response payload definition · Issue #22 · aliencube/azure-openai-sdk-proxy (github.com)](https://github.com/aliencube/azure-openai-sdk-proxy/issues/22)
    - [\[OpenAPI\] Add endpoint for list of deployment models](https://github.com/aliencube/azure-openai-sdk-proxy/issues/169)
    - [\[OpenAPI\] Add endpoint for list of events](https://github.com/aliencube/azure-openai-sdk-proxy/issues/179)
    - [\[OpenAPI\] Add security auth](https://github.com/aliencube/azure-openai-sdk-proxy/issues/174)

- **Playground** : 6건
  - [\[Playground\] Refactoring `OpenAIApiClient`](https://github.com/aliencube/azure-openai-sdk-proxy/issues/163) / 앱이 동작하려면 apiclient부터 수정해야함. openai api 엔드포인트는 백엔드에서 설정할 수 있도록. 그럼 프론트에서는 배포모델과 토큰을 전달하면, 백단에서 프록시 엔드포인트를 지정해 줄것 같음.
  - [\[Playground\] Component - list of events - page redirection](https://github.com/aliencube/azure-openai-sdk-proxy/issues/182)
  - [\[Playground\] Component - list of events](https://github.com/aliencube/azure-openai-sdk-proxy/issues/181)
  - [\[Playground\] Component for auth](https://github.com/aliencube/azure-openai-sdk-proxy/issues/177)
  - [\[Playground\] Component - list of deployment models](https://github.com/aliencube/azure-openai-sdk-proxy/issues/172)
  - [\[Playground\] Component - button to display a given input](https://github.com/aliencube/azure-openai-sdk-proxy/issues/171)
- **Backend API** : 9건
  - [\[Backend API\] Implement endpoint for list of events](https://github.com/aliencube/azure-openai-sdk-proxy/issues/180)
  - [\[Backend API\] Implementation for internal auth](https://github.com/aliencube/azure-openai-sdk-proxy/issues/176)
  - [\[Backend API\] Interface design for internal auth](https://github.com/aliencube/azure-openai-sdk-proxy/issues/175)
  - [\[Backend API\] Implement endpoint for list of deployment models](https://github.com/aliencube/azure-openai-sdk-proxy/issues/170)
  - [\[Backend API\] Builder pattern that returns `OpenAISettings`](https://github.com/aliencube/azure-openai-sdk-proxy/issues/166)
  - [\[Backend API\] `OpenAISettingsBuilder.WithAppSettings()`](https://github.com/aliencube/azure-openai-sdk-proxy/issues/167)
  - [\[Backend API\] `OpenAISettingsBuilder.WithKeyVault()`](https://github.com/aliencube/azure-openai-sdk-proxy/issues/168)
  - [\[Backend API\] Add extension method `AddOpenAISettingsFromKeyVault`](https://github.com/aliencube/azure-openai-sdk-proxy/issues/164)
  - [\[Backend API\] OpenAPI doc linting](https://github.com/aliencube/azure-openai-sdk-proxy/issues/20)
- **AppHost** : 1건
  - [\[AppHost\] Add Azure Key Vault orchestration](https://github.com/aliencube/azure-openai-sdk-proxy/issues/165)



## Epic, Feature/Story 목록 (참고)

- [\[Admin\] Proxy API key · Issue #188 · aliencube/azure-openai-sdk-proxy (github.com)](https://github.com/aliencube/azure-openai-sdk-proxy/issues/188)
  - [\[Backend API\] API Key generation #23](https://github.com/aliencube/azure-openai-sdk-proxy/issues/23)
  - [\[Backend API\] API Key handling #24](https://github.com/aliencube/azure-openai-sdk-proxy/issues/24)
  - [\[Backend API\] API Key store #25](https://github.com/aliencube/azure-openai-sdk-proxy/issues/25)
- [\[Playground\] Playground auth with GitHub · Issue #10 · aliencube/azure-openai-sdk-proxy](https://github.com/aliencube/azure-openai-sdk-proxy/issues/10)
- [\[Admin\] Admin page · Issue #7 · aliencube/azure-openai-sdk-proxy (github.com)](https://github.com/aliencube/azure-openai-sdk-proxy/issues/7)
  - [\[Admin\] Landing page #184](https://github.com/aliencube/azure-openai-sdk-proxy/issues/184)
  - [\[Admin\] Component: List of events #185](https://github.com/aliencube/azure-openai-sdk-proxy/issues/185)
  - [\[Admin\] Component: New event #186](https://github.com/aliencube/azure-openai-sdk-proxy/issues/186)
  - [\[Admin\] Component: Event details #187](https://github.com/aliencube/azure-openai-sdk-proxy/issues/187)
- [\[Playground\] Playground page · Issue #6 · aliencube/azure-openai-sdk-proxy (github.com)](https://github.com/aliencube/azure-openai-sdk-proxy/issues/6)
  - Feature/Story: [\[Playground\] List of deployment models #173](https://github.com/aliencube/azure-openai-sdk-proxy/issues/173)
    1. Task: [\[OpenAPI\] Add endpoint for list of deployment models #169](https://github.com/aliencube/azure-openai-sdk-proxy/issues/169)
    2. Task: [\[Backend API\] Implement endpoint for list of deployment models #170](https://github.com/aliencube/azure-openai-sdk-proxy/issues/170)
    3. Task: [\[Playground\] Component - button to display a given input #171](https://github.com/aliencube/azure-openai-sdk-proxy/issues/171)
    4. Task: [\[Playground\] Component - list of deployment models #172](https://github.com/aliencube/azure-openai-sdk-proxy/issues/172)



