[Aspire azure storage sample code](https://github.com/Azure-Samples/dotnet-aspire-connect-storage/tree/main/src/AspireStorage)

### Types

- Blob(binary large object): 대용량 컨텐츠를 이진 데이터로 저장
- Table: NoSQL, Key-가변value 쌍
- Queue: Message queue

### Package

- Aspire.Azure.Data.Tables => Client
- Aspire.Hosting.Azure.Storage => App host 

### Environment

Azure Cloud 설정은 code base로 진행할 경우 따로 bicep file을 필요로 하지 않음. 방법은 아래에 기술

Development 환경은 docker linux container 실행

```csharp
// App Host Program.cs
var builder = DistributedApplication.CreateBuilder(args);

// Aspire에서 storage account 생성까지 관리할 경우
var storage = builder.AddAzureStorage("storage");

if (builder.Environment.IsDevelopment())
{
    storage.RunAsEmulator();
}

// table service를 추가할 경우
var table = storage.AddTables("tables");
// queue service를 추가할 경우 
var queue = storage.AddQueues("queues");
// blob service를 추가할 경우
var blob = storage.AddBlobs("blobs");

builder.AddProject<Projects.WebAPI>("webapi")
       .WithExternalHttpEndpoints()
       // storage connection info를 web api project 환경변수에 주입함
       .WithReference(table);
```
기존 storage account를 이용하고 싶다면

```csharp
- var storage = builder.AddAzureStorage("storage");
+ var tables = builder.AddConnectionString("<connection-string>");
```

다음은 client에서 사용할 경우를 기술함
```csharp
// web api Program.cs
// App Host에서 생성한 table connection과 parameter가 동일해야 함
// 주입된 connection info를 가져와 TableServiceClient 서비스 생성
builder.AddAzureTableClient("tables");
```

```csharp
// use case in api endpoint
var tsc = app.Services.GetRequiredService<TableServiceClient>();
// storage account의 table service에서 api에 사용할 table client 생성하기
var table = tsc.GetTableClient("<some_table_for_api>");
// table이 존재하지 않을 경우 생성함
await table.CreateIfNotExistsAsync();
```
Local build의 경우 storage container가 docker에서 실행되며 컨테이너 내부에서 각 포트 별로 서비스가 쪼개져서 실행됨

```bash
2024-08-28T05:49:07.6365935 Azurite Blob service is starting at http://0.0.0.0:10000/
2024-08-28T05:49:07.6517104 Azurite Blob service is successfully listening at http://0.0.0.0:10000/
2024-08-28T05:49:07.6517304 Azurite Queue service is starting at http://0.0.0.0:10001/
2024-08-28T05:49:07.6581897 Azurite Queue service is successfully listening at http://0.0.0.0:10001/
2024-08-28T05:49:07.6582934 Azurite Table service is starting at http://0.0.0.0:10002/
2024-08-28T05:49:07.6616330 Azurite Table service is successfully listening at http://0.0.0.0:10002/
```

Azure에 deploy할 경우 resource group에 storage account가 생성됨 