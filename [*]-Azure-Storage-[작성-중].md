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

// table service를 추가할 경우
var table = storage.AddTables("tables");
// queue service를 추가할 경우 
var queue = storage.AddQueues("queues");
// blob service를 추가할 경우
var blob = storage.AddBlobs("blobs");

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