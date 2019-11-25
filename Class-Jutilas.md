# Jutilas

Jutilas is the class that contains the generic functions to develop an application.
This class implements the singleton pattern, so to get the Jutilas instance you need to use the `getInstance()` method.
> Example: `Jutilas.getInstance()`.

## Method
[***Varius***](#varius)
* [void sortIgnoreCase(List&lt;String&gt; list)](#void-sortignorecaseliststring-list)
* [void setConf(String filePath, String param, String value, String head) throws FileException](#void-setconfstring-filepath-string-param-string-value-string-head)

[***System***](#system)
* [boolean openBrowser(String URL) throws IOException, URISyntaxException](#boolean-openbrowserstring-url)

[***Files***](#files)
* [void copyFile(String filePath, String toPath, CopyOption... copyOptions)](#void-copyfilestring-filepath-string-topath-copyoption-copyoptions)

***

## Varius
### `void sortIgnoreCase(List<String> list)`
This method order a String list while ignoring the difference between upper and lower case.

> Example:
> ```java
> List<String> list = new List<String>();
> // insert elements on list
> Jutilas.getInstance().sortIgnoreCase(list);
> ```

***

### `void setConf(String filePath, String param, String value, String head)`
> `throws FileException`

This method sets a configuration, based on key and value, and saves it to the file.  
Use the class ```java.util.Properties```.

**Parameters**:
* **filePath**, path to the file where you want to save the configurations
* **param**, key of configuration to be save
* **value**, value of configuration
* **head**, header to be inserted in the file

**Exceptions**:
* **FileException**,  exception raised if an I/O error is returned while working on the file

> Example:
> ```java
> Jutilas.getInstance().setConf("app.conf", "key", "val", "Configuration file");
> ```

***

## System

### `boolean openBrowser(String URL)`
> `throws IOException, URISyntaxException`

This method opens the default browser of the operating system, which will load the _URL_ passed as an argument.

**Return:**  
Return true if success, false if `java.awt.Desktop` is not supported.

**Parameters:**
* **URL**, url to be open in browser

**Exceptions**:
* **URISyntaxException**, exception raised if past url syntax is not correct
* **IOException**, exception raised if the call to the operating system returns an input/output error

> Example:
> ```java
> Jutilas.getInstance().openBrowser("https://github.com/d3v4s");
> ```

***

## File

### `void copyFile(String filePath, String toPath, CopyOption... copyOptions)`
> `throws FileException`