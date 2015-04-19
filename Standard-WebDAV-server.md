# Standard WebDAV server<br>[![Warning](http://files.softicons.com/download/web-icons/web-red-buttons-by-axialis-team/png/24/Warning.png) Obsolete]

It represents a normal way to access data. It can allow a user to share (unsecured) a folder of the computer.

***

### Access to resources
It accesses directly to resources on the root directory specified in the `HTTPServerSettings` instance.

If the server receive `GET /public/chocolate.exe HTTP/1.1` and the `<resource_root>` used is `D:\Documents\WebDAVServer`, the resource will be `D:\Documents\WebDAVServer\public\chocolate.exe`.

### Classes
* _webdav.server.standard._`StandardResource`
* _webdav.server.standard._`StandardResourceManager`

### How to use
First, you will have to import the class :
```java
import webdav.server.standard.StandardResourceManager;
```
Then, you will have to create the `HTTPServerSettings` instance for the `HTTPServer` with `StandardResourceManager.class` :
```java
HTTPServerSettings settings = new HTTPServerSettings(
  /* [...] */ StandardResourceManager.class /* [...] */
);
```


### Quick use of a standard WebDAV server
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
