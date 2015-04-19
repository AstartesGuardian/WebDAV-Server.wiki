# User management
Because it can useful to have different rights for different users (guests, members, server master, etc), the server is able to manage users with a <b>username</b> and a <b>password</b>, giving a list of rights to bound the user access.

## Login mechanism
When a request is received by the server, the <b>Authentication Manager</b> (`abstract class HTTPAuthenticationManager`) will try to get the current user from the HTTP socket.
* If an `Authorization` header exists, so the user will be created from that.
* If no `Authorization` header is detected, a default user (guest) will be used (with default rights)
* If an `Authorization` header exists but the information are not valid, the default user will be used.

## Right mechanism
To compute the request received, the server check if the selected user (from the Authentication Manager) has the right corresponding to the action. Depending the request, many rights can be involved, requesting all of them to be authorized.

## User creation
The user is created/provided by the class `HTTPAuthenticationManager` when the server needs to get information of a specific user (using a <b>username</b>, <b>no password</b>).
The user has to be returned in the call of functions :
* `getDefaultUser()`
* `getUser(String username)`

#### Creation
The `HTTPUser` is just the interface between the server and the user database. It will be required to find the user with the <b>username</b> specified in parameters and get the <i>password</i> and/or the <i>rights</i>.
```java
HTTPUser user1 = new HTTPUser(username, password, rights);
HTTPUser user2 = new HTTPUser(username, password); // with default rights (read only rights)
```

#### Give full rights to a user
It is possible to give full rights to a user regardless the rights given before and after this definition.
```java
user.giveAllRights(true);
```

## Rights table
<table>
  <tr>
    <td><b>Attribute name</b></td>
    <td><b>Description</b></td>
    <td><b>Type</b></td>
  </tr>
  <tr>
    <td><b>webname</b>::get</td>
    <td>Give the right to <i>get</i> the name/webname of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>visible</b>::get</td>
    <td>Give the right to <i>get</i> the visible status of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>time</b>::creation::get</td>
    <td>Give the right to <i>get</i> the creation date of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>time</b>::lastmodified::get</td>
    <td>Give the right to <i>get</i> the last modified date of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>path</b>::get</td>
    <td>Give the right to <i>get</i> the path of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>type</b>::get</td>
    <td>Give the right to <i>get</i> the type of a resource (ResourceType)</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>lock</b>::check</td>
    <td>Give the right to <i>check</i> if a lock is taken on a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>lock</b>::get</td>
    <td>Give the right to <i>get</i> information about taken locks of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>lock</b>::set</td>
    <td>Give the right to <i>set</i> a lock on a resource</td>
    <td>write</td>
  </tr>
  <tr>
    <td><b>lock</b>::remove</td>
    <td>Give the right to <i>remove</i> a lock on a resource</td>
    <td>write</td>
  </tr>
  <tr>
    <td><b>property</b>::get</td>
    <td>Give the right to <i>get</i> the value of a property of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>property</b>::set</td>
    <td>Give the right to <i>set</i> the value of a property of a resource</td>
    <td>write</td>
  </tr>
  <tr>
    <td><b>property</b>::remove</td>
    <td>Give the right to <i>remove</i> the value of a property of a resource</td>
    <td>write</td>
  </tr>
  <tr>
    <td><b>children</b>::get</td>
    <td>Give the right to <i>get</i> the children resource of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>content</b>::get</td>
    <td>Give the right to <i>get</i> the content of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>content</b>::set</td>
    <td>Give the right to <i>set</i> the content of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>size</b>::get</td>
    <td>Give the right to <i>get</i> the size of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>mimetype</b>::get</td>
    <td>Give the right to <i>get</i> the mimetype of a resource</td>
    <td>read</td>
  </tr>
  <tr>
    <td><b>file</b>::create</td>
    <td>Give the right to <i>create</i> a <i>file</i> resource</td>
    <td>write</td>
  </tr>
  <tr>
    <td><b>directory</b>::create</td>
    <td>Give the right to <i>create</i> a <i>directory</i> resource (also called collection)</td>
    <td>write</td>
  </tr>
  <tr>
    <td><b>link</b>::create</td>
    <td>Give the right to <i>create</i> a <i>link</i> resource</td>
    <td>write</td>
  </tr>
  <tr>
    <td><b>delete</b></td>
    <td>Give the right to <i>delete</i> a resource</td>
    <td>write</td>
  </tr>
  <tr>
    <td><b>move</b></td>
    <td>Give the right to <i>move/rename</i> a resource</td>
    <td>write</td>
  </tr>
</table>

## Full rights
```java
String[] rights = new String[]
{ // rights : full (read/write)
	"webname::get",
	"visible::get",
	"time::creation::get",
	"time::lastmodified::get",
	"path::get",
	"type::get",
	"lock::check",
	"lock::remove",
	"lock::set",
	"lock::get",
	"property::set",
	"property::get",
	"property::remove",
	"children::get",
	"content::set",
	"content::get",
	"size::get",
	"mimetype::get",

	"file::create",
	"directory::create",
	"link::create",

	"move",
	"delete"
}
```

## Read only
```java
String[] rights = new String[]
{ // rights : read only
	"webname::get",
	"visible::get",
	"time::creation::get",
	"time::lastmodified::get",
	"path::get",
	"type::get",
	"lock::check",
	"lock::get",
	"property::get",
	"children::get",
	"content::get",
	"size::get",
	"mimetype::get"
}
```

## Example

```java
public class HTTPDefaultAuthentication extends HTTPAuthenticationManager
{
    public HTTPDefaultAuthentication(String realm)
    {
        super(realm);
    }

    @Override
    protected HTTPUser getDefaultUser()
    {
        HTTPUser user = new HTTPUser("Guest", "");
        user.giveAllRights(true); // guest user has full rights
        return user;
    }

    @Override
    protected HTTPUser getUser(String username)
    {
        HTTPUser user = new HTTPUser(username, "");
        user.giveAllRights(true); // logged user has full rights
        return user;
    }
}
```