# JoggerDebug
> Extends [Jogger](https://github.com/d3v4s/jogger/wiki/Class-Jogger)

> Package [jogger](https://github.com/d3v4s/jogger/tree/master/jogger/src/jogger)  
> File [JoggerDebug.java](https://github.com/d3v4s/jogger/tree/master/jogger/src/jogger/JoggerDebug.java)

JoggerDebug is the class to manage the debug logs of an application.  
This class is an extension of [Jogger](https://github.com/d3v4s/jogger/wiki/Class-Jogger) class.

## Constructs
* [JoggerDebug()](#)
* [JoggerDebug(String nameLog)](#)
* [JoggerDebug(String nameLog, Integer maxSizeBytes)](#)

***

### `JoggerDebug()`

This is a simple construct.

> Example:
> ```java
> JoggerDebug j = new JoggerDebug();
> ```

### `JoggerDebug(String logName)`

This construct set the log name.

**Parameters:**
* **logName**, name for log file

> Example:
> ```java
> JoggerDebug j = new JoggerDebug("log_name");
> ```

### `JoggerDebug(String logName, Integer maxSizeBytes)`

This construct set the log name and the max size of log file.

**Parameters:**
* **logName**, name for log file
* **maxSizeBytes**, maximum size of log file, in bytes

> Example:
> ```java
> JoggerDebug j = new JoggerDebug("log_name", 1024000);
> ```

***

## Methods

* [**Get and Set**](#get-and-set)
  * [public boolean isDebug()](#)
  * [void setDebug(boolean debug)](#)
  * [boolean isPrintStackTrace()](#)
  * [void setPrintStackTrace(boolean printStackTrace)](#)

* [**Log**](#log)
  * [](#)
  * [](#)
  * [](#)
  * [](#)
  * [](#)
  * [](#)
  * [](#)
  * [](#)
  * [](#)
  * [](#)
  * [](#)
  * [](#)

* [**Protected**](#protected)
  * [boolean tryLock()](#boolean-trylock)
  * [void tryUnlock()](#void-tryunlock)

> Check the class parent [Jogger](https://github.com/d3v4s/jogger/wiki/Class-Jogger)
for other methods.

***

### Get and Set

#### `boolean isDebug()`

This method check if the application is on debug mode.
> Default _false_

**Return:**  
Return true if the application is on debug mode, false otherwise.

> Example:
> ```java
> JoggerDebug joggerDebug = new JoggerDebug();
> if (joggerDebug.isDebug()) {
>	// your code
> }
> ```

#### `void setDebug(boolean debug)`

This method active or disable the debug mode.

**Parameters:**
* **debug**, true for active it, false otherwise

> Example:
> ```java
> JoggerDebug joggerDebug = new JoggerDebug();
> joggerDebug.setDebug(true);
> ```

#### `boolean isDebug()`

This method check if the application is on debug mode.
> Default _false_

**Return:**  
Return true if the application is on debug mode, false otherwise.

> Example:
> ```java
> JoggerDebug joggerDebug = new JoggerDebug();
> if (joggerDebug.isDebug()) {
>	// your code
> }
> ```

#### `void setDebug(boolean debug)`

This method active or disable the debug mode.

**Parameters:**
* **debug**, true for active it, false otherwise

> Example:
> ```java
> JoggerDebug joggerDebug = new JoggerDebug();
> joggerDebug.setDebug(true);
> ```

#### `boolean isPrintStackTrace()`

This method check if the print of stack trace on log is active.
> Default _true_

**Return:**  
Return true if the print of stack trace is active, false otherwise.

> Example:
> ```java
> JoggerDebug joggerDebug = new JoggerDebug();
> if (joggerDebug.isPrintStackTrace()) {
>	// your code
> }
> ```

#### `void setPrintStackTrace(boolean printStackTrace)`

This method active or disable the print of stack trace on log.

**Parameters:**
* **printStackTrace**, true for active it, false otherwise

> Example:
> ```java
> JoggerDebug joggerDebug = new JoggerDebug();
> joggerDebug.setDebug(true);
> joggerDebug.setPrintStackTrace(false);
> ```

### Log

#### `void writeLog(String write)`
> Override [`void writeLog(String write)`](https://github.com/d3v4s/jogger/wiki/Class-Jogger#void-writelogstring-write)
of [Jogger](https://github.com/d3v4s/jogger/wiki/Class-Jogger)

This method write, the string passed in input, on the debug log only if
the debug mode is enable.

**Parameters:**
* **write**, string to be writer on debug log file

> Example:
> ```java
> JoggerDebug joggerDebug = new JoggerDebug();
> joggerDebug.setDebug(true);
> joggerDebug.writeLog("DEBUG ENABLED");
> ```

***

#### `String getLogFilePath()`
> `throws LogFileException`

This method get the path of log file to work on.

**Return:**  
Return the string with the path of log file to work on.

**Exceptions:**
* **LogFileException**, exception raised if an error is return while working on the log file

> Example:
> ```java
> Jogger jogger = new Jogger();
> String logFilePath = jogger.getLogFilePath();
> ```

***

#### `File getFile()`
> `throws LogFileException`

This method get the log file to work on.

**Return:**  
Return the log file to work on.

**Exceptions:**
* **LogFileException**, exception raised if an error is return while working on the log file

> Example:
> ```java
> Jogger jogger = new Jogger();
> File logFile = jogger.getFile();
> ```

***

#### `File getFileIfExists()`
> `throws LogFileException`

This method get the log file to work on, only if it exists.

**Return:**  
If the log file exists return it, otherwise return null.

**Exceptions:**
* **LogFileException**, exception raised if an error is return while working on the log file

> Example:
> ```java
> Jogger jogger = new Jogger();
> File logFile = jogger.getFileIfExists();
> ```

***

### Protected

#### `boolean tryLock()`
> `throws LockLogException`

This method is used to implement _Jogger-Lock_.  
It check if _Jogger-Lock_ is enable,
then in this case try to lock the file using the class `java.util.concurrent.locks.ReentrantLock`.
For more info ~~[Jogger-Lock](#)~~.

**Return:**  
Return true if _Jogger-Lock_ is disable or the lock is successful, false otherwise.

**Exceptions:**
* **LockLogException**, exception raised if the timeout for the lock expires

***

#### `void tryUnlock()`

This method is used to implement _Jogger-Lock_.  
It check if _Jogger-Lock_ is enable,
then in this case unlock the file using the class `java.util.concurrent.locks.ReentrantLock`.
For more info ~~[Jogger-Lock](#)~~.

***
