# [#20 task] OpenAPI linting 목표와 작업정의
> 작성자 : 박태영
> https://github.com/aliencube/azure-openai-sdk-proxy/issues/20

## 1차분석

### 작업목표 : 쉽고 편하게 API 엔드포인트를 문서화하자!
- 서비스를 정확하게 문서화하는 데 필요한 작업량을 최소화
- 분리된 서비스를 이해하고 연결하는 데 필요한 작업량을 최소화
- ==이러한 목표를 위해서 OpenAPI, 이른바 Swagger를 도입할것임==
> OpenAPI는 명세이며, SwaggerUI는 이러한 명세를 구현한 오픈소스

- ==원리를 간략히 설명하자면==
  - `openapi.json`과 같이 api의 기능을 설명하는 json 형태의 문서가 생성되며, 
  - 이를 기반으로 swaggerUI 같은 도구가 구동됨. 
  - 이를 정의할 때는 컨트롤러, 모델 등에 각주에 XML 태그를 사용해 정의하거나, annotation을 사용할 수도 있음. 
  - 정의하는 내용은 엔드포인트의 제목, 내용, 필드별 필수값 여부, 필드별 예시값, 예시응답, 언제 어떤 http 응답코드가 반환되는지 설명
  - 보안을 고려해서 `/swagger` 엔드포인트 접근시 권한을 요구할 수 있음
  - 더 깊이 알아보려면 [ms learn| getting-started-with-swashbuckle](https://learn.microsoft.com/ko-kr/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-8.0&tabs=visual-studio-code)를 추천함

### 작업정의 : 의존성추가, 규칙정의, 규칙검사기, 배포파이프라인연결, 팀원들과 의사소통..
- 프로젝트에 `Swashbucke` 관련 의존성 추가
  - 린팅을 위해서는 `Swashbuckle.AspNetCore.Annotations`가 꼭 포함되었으면 좋겠음
- 린트 규칙 정의하기 : 어떤 컨트롤러, 모델에 대해서, 어디까지 작성할까?
- 린트 규칙을 검사하는 `Roslyn 분석기` 작성, nuget 패키지로 말아 배포
- github actions 파이프라인에 포함
- 팀원들에게 `OpenAPI 도입의 목표`를 설명, Best Practice 공유해서 긍정적인 피드백 루프를 주기, 필요한 경우 팀원들을 독려하기
- 만약 린트 규칙 검사에 실패한 경우 배포 파이프라인을 계속할지는 팀원들과 다같이 고민
  
### 작업시기 : 배포파이프라인/API 구현이전
- ==OpenAPI 도입의 목표 설명과 배포 여부 판단은 배포 파이프라인 구성 전에,==
- Roslyn 분석기 구현은 가능하면 API 엔드포인트 코드 작성과 배포 파이프라인 구성 이전, 혹은 API 구현 작업진행 50% 이전에는 완료되면 좋겠음

### 기타의견

#### 😊 린트규칙을 검사하는 과정이 괴롭지 않으면 좋겠음
- **자동화하자!**
  - 그리고 린트 규칙은 사람 손을 거치지 않고 깃헙 액션 등 자동화했으면 좋겠음 
  - 사람 손을 탄다면 규칙을 검사하는 사람도 당하는 사람도 서로 힘들것 같음 
- **긍정적인 피드백을 주고받자!**
  - 함께 정한 규칙을 지키는 것은 중요하지만 그 과정이 결코 괴롭지 않으면 좋겠음
  - 좋았던 점을 공유하면 모두가 좋았던 점을 본받을 수 있게됨
  - 따라서 안좋은 점을 꺼내어 지적하기보다, 디스코드 내에선 좋았던 점을 공유하면 좋겠음


#### 🥊 Swashbuckle.AspNetCore.Annotations 도입 강력 주장!
- ==아래와 같이 각주내 XML로 정의된 경우 파싱하기 까다로울 것 같으므로==
- ==린팅을 위해 꼭 `Swashbuckle.AspNetCore.Annotations`를 도입하면 좋겠음== <<
```c#
/** XML로 정의된 버전 */
/// <summary>
/// This is a summary of the API endpoint.
/// </summary>
/// <param name="id">The ID of the item</param>
/// <returns>Returns the item details</returns>
[HttpGet("{id}")]
public ActionResult<Item> GetItem(int id)
{
    // Implementation
}
```
```c#
/**  annotation으로 정의된 버전 */
[HttpGet("{id}")]
[SwaggerOperation(Summary = "Gets an item by ID", Description = "Returns the details of the item specified by the ID.")]
[SwaggerResponse(200, "Returns the item details")]
[SwaggerResponse(404, "Item not found")]
public ActionResult<Item> GetItem(int id)
{
    // Implementation
}
```
- 패키지 적용 샘플코드 https://github.com/dotnet/AspNetCore.Docs/tree/main/aspnetcore/tutorials/web-api-help-pages-using-swagger/samples/6.x/SwashbuckleSample
- 적용방법 ms learn https://learn.microsoft.com/ko-kr/training/modules/improve-api-developer-experience-with-swagger/1-introduction
- 스토리, task 모음
  - task [Backend API] OpenAPI doc linting #20
  - story [OpenAPI] OpenAPI spec #183 https://github.com/aliencube/azure-openai-sdk-proxy/  issues/183
  - task [OpenAPI] Add endpoint for list of events #179
  - task [OpenAPI] Add security auth #174
  - task [OpenAPI] Add endpoint for list of deployment models #169

### 저스틴님의 코멘트
- ==OpenAPI 린팅을 위한 도구는 VSCode 익스텐션 중에 이게 제일 좋습니다==: https://marketplace.visualstudio.com/items?itemName=stoplight.spectral
  - 생성된 openapi.json을 파일저장 또는 타이핑시 린트해주는 확장
  - 아무래도 shift-left 해서 로컬에서 먼저 할 것 다 하고 넘기는 게 좋음
  - ==태영 첨언) swagger json이 런타임에 생성되므로, 이런 명령어나 다른 패키지를 사용해 json을 떨구고 린팅할 필요가 있음. 혹은 구구절절 닷넷 분석코드를 짜거나..== `curl https://localhost:5001/swagger/v1/swagger.json -o swagger.json`
- 물론 깃헙 액션에도 이 spectral CLI로 돌려서 한 번 더 체크하면 좋습니다: https://stoplight.io/open-source/spectral
  - 태영 첨언) 마찬가지로 생성된 openapi.json을 린팅해주는 도구

### 건의,질문
- (추가의견) ==task추가 [OpenAPI] 깃커밋하면 빌드/curl/린팅 자동화, 확장프로그램 설정, 깃헙 액션에서 린팅검사==
- (추가의견) ==OpenAPI 건은 작업순서상 개발 전에 완료되면 가장 좋을거 같아요==

### 팀 질문
- 나연님 왜 swagger.json을 다운받아야하는지 의문임, 저스틴님과 논의해봄
- 지현님 OpenAPI린팅이란? 
- 저스틴님 코멘트, 
  - annotation은 컨트롤러 베이스에 사용하는것, 우리는 미니멀 API라서 사용하지 않음
  - Swashbuckle는 자동으로 swagger 생성 (숙제도 그런식)
  - 린팅이라함은? 신택스 하이라이팅 말고, prettier처럼 규칙을 잘 지켰는지 검사, openapi 스펙에 따라 잘 작성했는지 검사
  - 한번 돌려봐야겠다!
- 언제 해야할까? 나중에? 미리? : 
  - shift-left 측면에서 먼저해보자! 린팅은 개발할때마다 필요하니
  - 그리고 프론트, 백엔드간 명세를 사전에 합의하기 위해 OpenAPI를 선행하면 좋겠음
- 궁극적으로는 database로 가겠지만, 현재로서는 정의된 요구사항이 없음
  - 현재로서는 appsettings를 기반으로 OpenAISettings 객체 반환하는 빌더패턴을 만들고
  - 그 다음에는 keyvault를 해보고
  - 그 다음에 멀티 이벤트를 해보고
  - 차근차근 함께 방향을 정하며 점진적으로 만들어나가고 싶음


## 팀 토의후 2차분석
- minimal controller `Swashbucke`, `spectral`

### `spectral` 사용방법

- 먼저 apiapp 분석이 필요하다
- https://docs.stoplight.io/docs/spectral/01baf06bdd05a-create-a-ruleset

#### asis 분석
- swagger 설정 :  `src/AzureOpenAIProxy.ApiApp/Extensions/ServiceCollectionExtensions.cs` > `AddOpenApiService` 부분에서 OpenAPI 설정을 함
- 각 엔드포인트별 OpenAPI 설정 : `src/AzureOpenAIProxy.ApiApp/Endpoints/WeatherForecastEndpoint.cs`와 같이 엔드포인트별로 요청/응답을 어노테이션, 메서드 체인 등으로 설정함
  - `src/AzureOpenAIProxy.ApiApp/Program.cs` 설정한 엔드포인트를 `app.AddWeatherForecast();` 구문과 같이 추가해줌

#### openapi 린팅 방법
- vscode/visual studio : `spectral`
- terminal : `spectral-cli`

#### vscode `spectral` 사용방법
- [github|spectral-rulesets](https://github.com/stoplightio/spectral-rulesets)
- [youtube|Stoplight Spectral Overview](https://www.youtube.com/watch?v=YNhllmIjjN0)

```shell
# .NET 프로젝트를 백그라운드에서 실행
dotnet run --project src/AzureOpenAIProxy.AppHost &

# .NET 프로젝트의 PID를 저장
DOTNET_PID=$!

# .NET 프로젝트가 완전히 기동될 때까지 대기 (필요에 따라 조정)
sleep 10

# Swagger 파일 다운로드
rm -f swagger.json
curl https://localhost:7001/swagger/v1.0.0/swagger.json -o swagger.json

# .NET 프로젝트 종료
kill $DOTNET_PID

# Spectral로 린트 수행
# node@18 버전으로 실행, node@20에서는 punycode 오류 출력됨
spectral lint swagger.json
```