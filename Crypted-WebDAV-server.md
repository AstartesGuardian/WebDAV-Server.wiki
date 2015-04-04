# Crypted WebDAV server


***

### Access to resources

It accesses directly to resources on the root directory specified in the `HTTPServerSettings` instance.

If the server receive `GET /public/chocolate.exe HTTP/1.1` and the `<resource_root>` used is `D:\Documents\WebDAVServer`, the resource will be `D:\Documents\WebDAVServer\public\chocolate.exe`.


### Classes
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


### Quick use of a crypted WebDAV server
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