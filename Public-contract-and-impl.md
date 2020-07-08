#### CancellationToken Design:

<br/>
<br/>
<br/>

![CancellationToken](https://user-images.githubusercontent.com/1471612/86963206-fd397b00-c118-11ea-9b7e-0fb3e5d24ca0.png)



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
storageClient.getBlobPropertiesWithRestResponse(params, 
   cancellationToken, 
   new Callback<BlobGetPropertiesResponse>() {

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