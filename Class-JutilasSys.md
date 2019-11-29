# JutilasSys

> Package [jutilas.utils](https://github.com/d3v4s/jutilas/tree/master/jutilas/src/jutilas/utils)  
> File [JutilasSys.java](https://github.com/d3v4s/jutilas/blob/master/jutilas/src/jutilas/utils/JutilasSys.java)

JutilasSys is the class that contains the methods to get the info of operating system.  
This class implements the singleton pattern, so to get the JutilasSys instance you need to use the `getInstance()` method.
> Example: `JutilasSys.getInstance()`.

## Methods

* [**Get**](#get)
  * [String getRunPath()](#string-getrunpath)
  * [String getOsName()](#string-getosname)
  * [String getOsArch()](#string-getosarch)
  * [String getOsUser()](#string-getosuser)
  * [String getPathUsrHome()](#string-getpathusrhome)

* [**OS Type**](#os-type)
  * [boolean isLinux()](#boolean-islinux)
  * [boolean isMac()](#boolean-ismac)
  * [boolean isWindows()](#boolean-iswindows)

* [***Others***](#others)
  * [String getSystemInfo(Double sysAvrg)](#string-getsysteminfodouble-sysavrg)
  * [double getSystemLoadAverage(int timeSleep)](#double-getsystemloadaverageint-timesleep)

***

### Get

#### `String getRunPath()`

This method get the directory where the app was run.

**Returns**:
Return the String path to directory

> Example:
> ```java
> String runPath = JutilasSys.getInstance().getRunPath();
> ```

#### `String getOsName()`

This method get the OS name.

**Returns**:
Return the String containing the OS name

> Example:
> ```java
> String osName = JutilasSys.getInstance().getOsName();
> ```

#### `String getOsArch()`

This method get the architecture of OS.

**Returns**:
Return the String containing the OS architecture

> Example:
> ```java
> String osArch = JutilasSys.getInstance().getOsArch();
> ```

#### `String getOsUser()`

This method get the user of OS, that executed the app.

**Returns**:
Return the String containing username

> Example:
> ```java
> String username = JutilasSys.getInstance().getOsUser();
> ```

#### `String getPathUsrHome()`

This method get the path to user home.

**Returns**:
Return the String containing path to user home

> Example:
> ```java
> String userHome = JutilasSys.getInstance().getPathUsrHome();
> ```

***

### OS Type

#### `boolean isLinux()`

This method check if OS is GNU/Linux.

**Returns**:
Return true if OS is GNU/Linux, false otherwise

> Example:
> ```java
> if (JutilasSys.getInstance().isLinux()) {
>	// your code
> }
> ```

#### `boolean isMac()`

This method check if OS is MacOS.

**Returns**:
Return true if OS is MacOS, false otherwise

> Example:
> ```java
> if (JutilasSys.getInstance().isMac()) {
>	// your code
> }
> ```

#### `boolean isWindows()`

This method check if OS is Windows.

**Returns**:
Return true if OS is Windows, false otherwise

> Example:
> ```java
> if (JutilasSys.getInstance().isWindows()) {
>	// your code
> }
> ```

***

### Others

#### `String getSystemInfo(Double sysAvrg)`

This method get a string with the system info.

**Returns**:
Return the system info. The output format like this:  
> ```
> OS: linux
> Arch: amd64
> User: devas
> CPU: 12%
> ```

**Parameters**:
* **sysAvrg**, if you have already calculate the cpu
load average, then pass it, otherwise pass null and it
will be calculated automatically.

> Example:
> ```java
> String sysInfo = JutilasSys.getInstance().getSystemInfo(null);
> ```

#### `double getSystemLoadAverage(int timeSleep)`
> `throws IOException`

This method calculate the load average of OS.

**Returns**:
Return the system load average calculated.

**Parameters**:
* **timeSleep**, waiting time to compare load

**Exceptions**:
* **IOException**, exception thrown if the system call return a I/O error

> Example:
> ```java
> double loadAverage = JutilasSys.getInstance().getSystemLoadAverage(1000);
> ```

***
