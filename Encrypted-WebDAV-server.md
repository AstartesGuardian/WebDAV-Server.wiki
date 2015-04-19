# Encrypted WebDAV server<br>[![Warning](http://files.softicons.com/download/web-icons/web-red-buttons-by-axialis-team/png/24/Warning.png) Obsolete]

***

### Access to resources

It accesses directly to resources on the root directory specified in the `HTTPServerSettings` instance.

If the server receive `GET /public/chocolate.exe HTTP/1.1` and the `<resource_root>` used is `D:\Documents\WebDAVServer`, the resource will be `D:\Documents\WebDAVServer\public\chocolate.exe`.

Before every GET request and POST request, it will decrypt the content of the file and send it in the response of the request. It will do the same with the PUT request to keep it encrypted on the server and decrypted for the user.


### Classes
* _webdav.server.localCrypted._`ICrypter`
* _webdav.server.localCrypted._`CipherCrypter`
* _webdav.server.localCrypted._`LocalCryptedResource`
* _webdav.server.localCrypted._`LocalCryptedResourceManager`


### How to use
First, you will have to import the class :
```java
import webdav.server.localCrypted.LocalCryptedResourceManager;
```
Then, you will have to create the `HTTPServerSettings` instance for the `HTTPServer` with `LocalCryptedResourceManager.class` :
```java
HTTPServerSettings settings = new HTTPServerSettings(
  /* [...] */ LocalCryptedResourceManager.class /* [...] */
);
```
Finally, you will have to set to the `LocalCryptedResourceManager` the encrypter and the key to use :
```java
LocalCryptedResourceManager.loadCipherCrypter(ICrypter.Algorithm.AES_ECB_PKCS5Padding);
LocalCryptedResourceManager.setKey("<my password>");
```

### Available encryptions
Different encryption/decryption algorithms can be found in the `enum` `ICrypter.Algorithm`.

**AES**
* AES_CBC_NoPadding
* AES_CBC_PKCS5Padding
* AES_ECB_NoPadding
* AES_ECB_PKCS5Padding

**DES**
* DES_CBC_NoPadding
* DES_CBC_PKCS5Padding
* DES_ECB_NoPadding
* DES_ECB_PKCS5Padding

**DESede**
* DESede_CBC_NoPadding
* DESede_CBC_PKCS5Padding
* DESede_ECB_NoPadding
* DESede_ECB_PKCS5Padding

But you can use your own encryption/decryption system by calling the constructor of `CipherCrypter` with the algorithm name to use, the transformation name string and the number of bytes of the secret key :
```java
new CipherCrypter("AES", "AES/CBC/NoPadding", 128/8);
```

### Quick use of a encrypted WebDAV server
```java
LocalCryptedResourceManager.loadCipherCrypter(ICrypter.Algorithm.AES_ECB_PKCS5Padding);
LocalCryptedResourceManager.setKey("<my password>");

HTTPServerSettings settings = new HTTPServerSettings(
  "WebDAV Server",
  HTTPCommand.getStandardCommands(),
  LocalCryptedResourceManager.class,
  "<my folder>"
);

HTTPServer s = new HTTPServer(1700, settings);
s.run(); // Run the server
```