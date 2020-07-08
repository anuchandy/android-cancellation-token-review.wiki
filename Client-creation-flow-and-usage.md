##### Async Client:

![StorageBlobAsyncClient](https://user-images.githubusercontent.com/1471612/86960903-1e986800-c115-11ea-9f76-d8a7a9fe3d67.png)


<br/>
<br/>

##### Usage:

```java
// Get Async Client
//
StorageBlobAsyncClient client = new StorageBlobAsyncClient.Builder()
     // storage config
    .setBlobServiceUrl(blobUrl)
    .setCredentialInterceptor(new SasTokenCredentialInterceptor(..))
     // transfer config
    .setRequiredNetworkType(NetworkType.CONNECTED)
    .setRequiresBatteryNotLow(true)
     // build
    .build();
```

```java
// Min param API
//
client.getBlobProperties(containerName, blobName, new Callback<BlobProperties>() {
  ...
});
```

```java
// Max param API
//

CancellationToken cancellationToken = CancellationToken.create();
// CancellationToken cancellationToken = CancellationToken.NONE; // if cancel is not desired;
//
client.getBlobPropertiesWithResponseResponse(containerName, 
    blobName, 
    <other-optional-params>,
    cancellationToken, 
    new Callback<BlobGetPropertiesResponse>() {
        ...
    });
```


<br/>
<br/>
<br/>
<br/>

##### Sync Client:


![StorageBlobClient](https://user-images.githubusercontent.com/1471612/86960949-340d9200-c115-11ea-9e84-c9e9fc12562b.png)

<br/>
<br/>

##### Usage:

```java
// Get Async Client
//
StorageBlobClient client = new StorageBlobClient.Builder()
     // storage config
    .setBlobServiceUrl(blobUrl)
    .setCredentialInterceptor(new SasTokenCredentialInterceptor(..)
     // build
    .build();
```

```java
// Min param API
//
BlobProperties properties = client.getBlobProperties(containerName, blobName);
```

```java
// Max param API
//

CancellationToken cancellationToken = CancellationToken.create();
// CancellationToken cancellationToken = CancellationToken.NONE; // if cancel is not desired;
//
BlobGetPropertiesResponse propertiesResponse = client.getBlobPropertiesWithResponseResponse(containerName, 
    blobName,
    <other-optional-params>,
    cancellationToken);
```
