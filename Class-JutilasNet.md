# JutilasNet

> Package [jutilas.utils](https://github.com/d3v4s/jutilas/tree/master/jutilas/src/jutilas/utils)  
> File [JutilasNet.java](https://github.com/d3v4s/jutilas/blob/master/jutilas/src/jutilas/utils/JutilasNet.java)

JutilasNet is the class that contains the networking methods.  
This class implements the singleton pattern, so to get the JutilasNet instance you need to use the `getInstance()` method.
> Example: `JutilasNet.getInstance()`.

## Methods

* [public ServerSocket createServerSocket(int... portList) throws NetworkExcepiton](#public-serversocket-createserversocketint-portlist)
* [boolean isAvailablePort(int port)](#boolean-isavailableportint-port)

***

#### `public ServerSocket createServerSocket(int... portList)`
> `throws NetworkExcepiton`

This method create a local socket with first available.

**Returns**:
Return the ServerSocket created.

**Parameters**:
* **portList**, list of ports where can try to create a socket

**Exceptions**:
* **NetworkExcepiton**, exception thrown if no ports available

> Example:
> ```java
> ServerSocket serverSocket = JutilasNet.getInstance().createServerSocket(8080, 8585, 4545, 7070);
> ```

#### `boolean isAvailablePort(int port)`

This check if the port passed is available.

**Returns**:
Return true if the port is available, false otherwise.

**Parameters**:
* **port**, port to be checked

> Example:
> ```java
> if (JutilasNet.getInstance().isAvailablePort(8080)) {
>	// your code
> }
> ```

***