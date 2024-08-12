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

### DB

 Azure PostgreSQL Flexible을 이용하며 SQL과 Entity Framework로 작성됨. Service Default에 Extension 형태로 존재하며 각 App builder에서 service에 DBConnection을 추가하여 사용함.

 CRUD 로직은 SQL로 작성되어 있으며 Entity Framework에선 모델 정의 및 호출만 함. 각 서비스 및 미들웨어에선 SQL Function을 호출하여 검증된 결과값으로 로직 실행.

[예시]

```sql
-- Event 공유 링크를 클릭하여 API Key를 부여받은 유저의 테이블
CREATE TABLE aoai.event_attendee (
    user_id character varying(128) NOT NULL,
    event_id character varying(50) NOT NULL,
    active boolean NOT NULL,
    api_key character varying(36) NOT NULL
);

-- Event 참여자 추가 SQL 함수
-- API Key는 단순 uuid를 생성하여 eventid 및 userid에 매핑해서 사용
CREATE FUNCTION aoai.add_event_attendee(p_user_id character varying, p_event_id character varying) RETURNS uuid
    LANGUAGE plpgsql
    AS $$
DECLARE
    v_api_key character varying;
BEGIN
	SELECT api_key INTO v_api_key FROM aoai.event_attendee WHERE user_id = p_user_id AND event_id = p_event_id;

    IF v_api_key IS NULL THEN
		v_api_key := aoai.gen_random_uuid();

		INSERT INTO aoai.event_attendee(user_id, event_id, active, api_key)
		VALUES (p_user_id, p_event_id, true, v_api_key);
	END IF;

    RETURN v_api_key;
END;
```

```csharp
// AttendeeService.cs
public async Task<string> AddAttendeeAsync(string userId, string eventId)
{
    var result = await db.Set<AttendeeApiKey>()
        .FromSqlRaw(
            "SELECT * FROM aoai.add_event_attendee(@userId, @eventId)",
            new NpgsqlParameter("@userId", userId),
            new NpgsqlParameter("@eventId", eventId)
        )
        .ToListAsync();

    if (result.Count == 0)
        throw new NpgsqlException("Failed to add attendee");

    return result[0].ApiKey.ToString();
}
```

### Authorization

time-limited API key and endpoint

api key 형식: event-id@shared-code/email-address

- Registration page의 경우 jwt를 이용, user id string으로 event attend 및 auth를 진행 (e-mail?)
- Playground의 경우 api key를 이용, Request Context 모델로 OpenAI 요청 처리

Middleware를 이용해 JWT Scheme과 API Scheme을 나눠 놓음. Route 매핑에서 Authorize Attribute를 통해 인증방식 선택, http header 데이터를 지정한 authorize handler에 넘겨 처리함.