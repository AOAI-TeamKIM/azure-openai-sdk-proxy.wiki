[Aspire azure storage sample code](https://github.com/Azure-Samples/dotnet-aspire-connect-storage/tree/main/src/AspireStorage)

### Types

- Blob(binary large object): 대용량 컨텐츠를 이진 데이터로 저장
- Table: NoSQL, Key-가변value 쌍
- Queue: Message queue

### Package

- Aspire.Azure.Data.Tables => Client
- Aspire.Hosting.Azure.Storage => App host 

### Environment

Azure Cloud 설정 방법은 정리 중

Development 환경은 docker linux container 실행

```csharp

var builder = DistributedApplication.CreateBuilder(args);
var storage = builder.AddAzureStorage("storage");

if (builder.Environment.IsDevelopment())
{
    storage.RunAsEmulator();
}

var table = storage.AddTables("tables");
var queue = storage.AddQueues("queues");
var blob = storage.AddBlobs("blobs");

```

Storage container가 docker에서 실행되며 컨테이너 내부에서 각 포트 별로 서비스가 쪼개져서 실행됨