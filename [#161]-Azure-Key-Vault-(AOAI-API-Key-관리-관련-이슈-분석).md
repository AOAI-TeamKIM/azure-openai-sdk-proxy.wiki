## 관련 Issue 링크
- https://github.com/aliencube/azure-openai-sdk-proxy/issues/161

<br/><br/>

## Azure Key Vault란 무엇인가?
- Secret Key 등을 안전하게 저장하고 액세스하기 위한 클라우드 서비스
- 애플리케이션과 물리적으로 독립된 클라우드 인프라에서 Key를 관리함

<br/><br/>

## 이슈에서는 무엇을 요구하는지?
- `OpenAISettings`를 반환하는 `OpenAISettingsBuilder` 클래스를 만들기
    - 조건: Builder 패턴으로 구현
- `appsettings.json`에서 AOAI API Key를 가져오는 것이 아닌, Azure Key Vault 관련 인스턴스에서 AOAI 엑세스 정보를 읽어오는 `AddOpenAISettingsFromKeyVault` 확장 메서드 만들기
    - 현재 구현된 `AddOpenAISettingsFromAppSettings`는 삭제
    - `AddOpenAISettingsFromKeyVault`라는 확장 메서드로 다시 구현하기
- .NET Aspire Orchestrator에서 Azure Key Vault 인스턴스를 다른 애플리케이션에 퍼트리는 .NET Aspire Azure Key Vault component 구현하기 (확실하지 않음)

<br/><br/>

## 현재 구현된 상황AOAI Proxy repo에 구현된 상황
- 현재 `AzureOpenAIProxy.ApiApp.Extensions` 네임스페이스 내 `ServiceCollectionExtensions` 클래스에 `AddOpenAISettingsFromAppSettings` 메서드에서는 `appsettings.json`에서 AOAI API Key를 가져오고 있음

```csharp
/// <summary>
/// Adds the OpenAI configuration settings to the service collection by reading appsettings.json.
/// </summary>
/// <param name="services"><see cref="IServiceCollection"/> instance.</param>
/// <returns>Returns <see cref="IServiceCollection"/> instance.</returns>
public static IServiceCollection AddOpenAISettingsFromAppSettings(this IServiceCollection services)
{
    services.AddSingleton<OpenAISettings>(sp =>
    {
        var configuration = sp.GetService<IConfiguration>()
            ?? throw new InvalidOperationException($"{nameof(IConfiguration)} service is not registered.");

        var settings = configuration.GetSection(AzureSettings.Name).GetSection(OpenAISettings.Name).Get<OpenAISettings>()
            ?? throw new InvalidOperationException($"{nameof(OpenAISettings)} could not be retrieved from the configuration.");

        return settings;
    });

    return services;
}

```


<br/><br/>

## 빌더 패턴이란?
### 빌더 클래스 구현
```csharp
public class FruitBuilder
{
    private Fruit _fruit = new Fruit()

    public FruitBuilder WithName(string name)
    {
        _fruit.Name = name;
        return this;
    }

    public FruitBuilder WithColor(string color)
    {
        _fruit.Color = color;
        return this;
    }

    public FruitBuilder WithWeight(double weight)
    {
        _fruit.Weight = weight;
        return this;
    }

    public FruitBuilder WithTaste(string taste)
    {
        _fruit.Taste = taste;
        return this;
    }

    public Fruit Build()
    {
        return _fruit;
    }
}
```

### 실제 사용
```csharp
class Program
{
    static void Main(string[] args)
    {
        // Create a fruit using the builder
        Fruit apple = new FruitBuilder()
            .WithName("Apple")
            .WithColor("Red")
            .WithWeight(0.2)
            .WithTaste("Sweet")
            .Build();

        // Create another fruit
        Fruit banana = new FruitBuilder()
            .WithName("Banana")
            .WithColor("Yellow")
            .WithWeight(0.15)
            .WithTaste("Sweet")
            .Build();
        // Print the fruit information
        Console.WriteLine($"Name: {apple.Name}, Color: {apple.Color}, Weight: {apple.Weight} kg, Taste: {apple.Taste}");
        Console.WriteLine($"Name: {banana.Name}, Color: {banana.Color}, Weight: {banana.Weight} kg, Taste: {banana.Taste}");
    }
}
```



<br/><br/>

## 추가 정보
- 해당 작업은 AOAI에서 발급받은 API Key를 관리하는 작업(#23, 24, 25 와는 다름)
- 아직 물리적으로 Azure Key Vault, Database … 어디에 저장할 지는 정해지지 않음
    - 이는 #23, 24, 25에서 발급하는 토큰과 같이 저장될듯?
- 어디에 저장되든지, 그곳에서 가져오도록 구현해야함 (어디에서 가져오든 구현은 같다)
- 어디서 가져오는지는 중요하지 않다 → 가장 최소한의 형태로 구현하는 것 (에자일)
    - 그러므로 어디서 가져오는지에 중점을 맞추기보다, 어디서 가져와도 상관없으니, 가져오는 행위를 하는 구현을 만들 것

<br/><br/>

## 저스틴님에게 질문했던 것들
### Q. Azure OpenAI API Key는 애플리케이션(Admin Page)에서 발급할 수 있게 하는가? 아니면 관리자가 직접 AOAI에서 발급하여 Azure Key Vault에 추가해야 하는가?  

A. AOAI에서 발급받아서 Admin이 직접 프로젝트에 세팅해야함.  

IMO. 이는 에자일 방법론의 '작은 기능부터 하나하나 만들기' 원칙(?)에 따라 추후 기능이 확장될 수도 있을 것 같음  

<br/>

### Q. API Key를 물리적으로 어디에 저장되는가? Azure Key Vault? `appsettings.json`?  

A. 그건 정하면 됨 Azure Key Vault / Database ...  

IMO. 그러나 어디서 가져오는지는 상관없이, 가져오는 행위를 하는 어떤 추상화된 형태를 구현하는 것에 목표를 맞춰야 함  

