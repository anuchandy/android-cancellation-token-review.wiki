#### CancellationToken Design:

<br/>
<br/>
<br/>

![CancellationToken](https://user-images.githubusercontent.com/1471612/86960760-daa56300-c114-11ea-8cef-f66970a2ef58.png)



<br/>
<br/>
<br/>

#### Usage:

```java
CancellationToken cancellationToken = CancellationToken.create();
```

```java
// Invoke the first API with CancellationToken
//
storageClient.getBlobPropertiesWithRestResponse(params, cancellationToken, new Callback<BlobGetPropertiesResponse>() {
   @Override
   public void onResponse(BlobGetPropertiesResponse properties) {
      // ..
   }
   
   @Override
   public void onFailure(Throwable t) {
      // ..
   }
});
```

```java
// Invoke the second API with "same" CancellationToken
//
storageClient.deleteWithRestResponse(params, cancellationToken, new Callback<Void>() {
   @Override
   public void onResponse(Void ignored) {
      // ..
   }
   
   @Override
   public void onFailure(Throwable t) {
      // ..
   }
});
```

```java
// Cancel both calls.
cancellationToken.cancel();
```