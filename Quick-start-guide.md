# Quick start guide


***

### Configure
```java
HTTPServerSettings settings = new HTTPServerSettings(
  <server_name = "WebDav Server">,
  <command_list = HTTPCommand.getStandardCommands()>,
  <resource_manager_class = StandardResourceManager.class>,
  <resource_root = "">,
  <timeout = 5>,
  <nb_request_max_by_tcp_connection = 100>
);
```
**Legend**
<**description** = **defaultValue**>

### Constructor
```java
HTTPServer server = new HTTPServer(<port>, <settings>);
```

### Run the server
```java
server.run(); // blocking call
```
```java
new Thread(server).start(); // asynchronous call
```


### Fast use of a standard WebDAV server
```java
HTTPServerSettings settings = new HTTPServerSettings(
  "WebDAV Server",
  HTTPCommand.getStandardCommands(),
  StandardResourceManager.class,
  "<my folder>"
);

HTTPServer s = new HTTPServer(1700, settings);
s.run(); // Run the server
```

### Fast use of a crypted WebDAV server :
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