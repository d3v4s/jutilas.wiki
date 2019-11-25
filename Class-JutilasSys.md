# JutilasSys

JutilasSys is the class that contains the methods to interact with the operating system.  
This class implements the singleton pattern, so to get the JutilasSys instance you need to use the `getInstance()` method.
> Example: `JutilasSys.getInstance()`.

## Methods
* [public ServerSocket createServerSocket(int... portList) throws NetworkExcepiton](#public-serversocket-createserversocketint-portlist-throws-networkexcepiton)

***

#### `public ServerSocket createServerSocket(int... portList)`
> `throws NetworkExcepiton`

This method create a local socket with first available 

**Parameters**:
* **portList**, list of ports where can try to create a socket

**Returns**:
Return the ServerSocket created.

**Exceptions**:
* **NetworkExcepiton**, exception raised if past url syntax is not correct
* **IOException**, exception raised if no ports is available

> Example:
> ```java
> ServerSocket serverSocket = JutilasNet.getInstance().createServerSocket(8080, 8585, 4545, 7070);
> ```

***