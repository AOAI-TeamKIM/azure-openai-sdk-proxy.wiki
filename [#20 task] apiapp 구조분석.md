# [#20 task] apiapp 구조분석
- 주요 패키지
  - Azure.AI.OpenAI
  - Microsoft.AspNetCore.OpenApi
  - Swashbuckle.AspNetCore
  - ServiceDefaults

## minimal api
- [Tutorial: Create a minimal API with ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/tutorials/min-web-api?view=aspnetcore-8.0&tabs=visual-studio-code)
- [Swashbuckle 및 ASP.NET Core 시작](https://learn.microsoft.com/ko-kr/aspnet/core/tutorials/getting-started-with-swashbuckle?view=aspnetcore-8.0&tabs=visual-studio)
- [Work with OpenAPI documents](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwil-sPYg_mHAxVSc_UHHWU3Cv4QFnoECBcQAQ&url=https%3A%2F%2Flearn.microsoft.com%2Fen-us%2Faspnet%2Fcore%2Ffundamentals%2Fminimal-apis%2Fopenapi%3Fview%3Daspnetcore-8.0&usg=AOvVaw3x9clq6MCA8A4dd2MUZVFH&opi=89978449)

- minial api란, architected to create HTTP APIs with minimal dependencies. They're ideal for microservices and apps that want to include only the minimum files, features, and dependencies in ASP.NET Core.
- minimal api와 controller-based API
  - minimal api는, 기본적으로 호스트 클래스를 숨기고 함수를 람다 식으로 사용하는 확장 메서드를 통한 구성 및 확장성에 중점을 둠. 
    - 코드의 간결성을 유지하면서 유연한 확장을 가능하게 함
    - 코드 작성 초기부터 복잡한 구조를 강요하지 않고, 필요에 따라 점진적으로 확장할 수 있게 하여, 확장성과 유지보수성을 높이는 데 기여
  - minimal api는 의존성을 개발자가 직접 람다 내부에서 서비스 공급자에 접근해 직접 주입가능. 람다 인자로 의존성을 받아올 수도 있음.
  - controller api는 생성자, 속성을 통해 의존성을 주입받음
  - minimal api에서 지원되지 않는 기능
    - 모델 바인딩([IModelBinderProvider](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.modelbinding.imodelbinderprovider), [IModelBinder](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.modelbinding.imodelbinder))에 대한 기본 제공 지원이 없습니다. 사용자 지정 바인딩 shim을 사용하여 지원을 추가할 수 있습니다.
    - 유효성 검사([IModelValidator](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.modelbinding.validation.imodelvalidator))에 대한 기본 제공 지원이 없습니다.
    - [응용 프로그램 파트](https://learn.microsoft.com/en-us/aspnet/core/mvc/advanced/app-parts?view=aspnetcore-8.0) 또는 [응용 프로그램 모델에](https://learn.microsoft.com/en-us/aspnet/core/mvc/controllers/application-model?view=aspnetcore-8.0) 대한 지원이 없습니다. 자신만의 규칙을 적용하거나 구축할 수 있는 방법은 없습니다.
    - 기본 제공 뷰 렌더링 지원이 없습니다. 뷰를 렌더링하기 위해 [Razor Pages를](https://learn.microsoft.com/en-us/aspnet/core/tutorials/razor-pages/razor-pages-start?view=aspnetcore-8.0) 사용하는 것이 좋습니다.
    - [JsonPatch](https://www.nuget.org/packages/Microsoft.AspNetCore.JsonPatch/)에 대한 지원 없음
    - [OData](https://www.nuget.org/packages/Microsoft.AspNetCore.OData/)에 대한 지원 없음

```C#
app.AddWeatherForecast();
app.AddChatCompletions();
```

```C#
public static RouteHandlerBuilder AddWeatherForecast(this WebApplication app)
{
    var builder = app.MapGet(EndpointUrls.WeatherForecast, () =>
    {
        var forecast = Enumerable.Range(1, 5).Select(index =>
            new WeatherForecast
            (
                DateOnly.FromDateTime(DateTime.Now.AddDays(index)),
                Random.Shared.Next(-20, 55),
                summaries[Random.Shared.Next(summaries.Length)]
            ))
            .ToArray();
        return Results.Ok(forecast);
    })
    .Produces<WeatherForecast>(statusCode: StatusCodes.Status200OK, contentType: "application/json")
    .Produces(statusCode: StatusCodes.Status401Unauthorized)
    .Produces<string>(statusCode: StatusCodes.Status500InternalServerError, contentType: "text/plain")
    .WithTags("weather")
    .WithName("GetWeatherForecast")
    .WithOpenApi(operation =>
    {
        operation.Summary = "Get weather forecast";
        operation.Description = "Gets the weather forecast";
        return operation;
    });
    return builder;
}
```