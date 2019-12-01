# JoggerError
> Extends [Jogger](https://github.com/d3v4s/jogger/wiki/Class-Jogger)

> Package [jogger](https://github.com/d3v4s/jogger/tree/master/jogger/src/jogger)  
> File [JoggerError.java](https://github.com/d3v4s/jogger/tree/master/jogger/src/jogger/JoggerError.java)

JoggerError is the class to log the exception of an appllication.
This class is an extension of [Jogger](Class-Jogger) class.

* [**Constructs**](#constructs)
  * [JoggerError()](#joggererror-1)
  * [JoggerError(String nameLog)](#joggererrorstring-logname)
  * [JoggerError(String nameLog, Integer maxSizeBytes)](#joggererrorstring-logname-integer-maxsizebytes)

* [**Methods**](#methods)
  * [**Log**](#log)
    * [void writeLog(Exception exception)](#void-writelogexception-exception)
    * [void writeLog(String write)](#void-writelogstring-write)

> For other methods check the class parent
[Jogger](https://github.com/d3v4s/jogger/wiki/Class-Jogger).

***

## Constructs

### `JoggerError()`

This is a simple construct.

> Example:
> ```java
> JoggerError j = new JoggerError();
> ```

### `JoggerError(String logName)`

This construct set the log name.

**Parameters:**
* **logName**, name for log file

> Example:
> ```java
> JoggerError j = new JoggerError("log_name");
> ```

### `JoggerError(String logName, Integer maxSizeBytes)`

This construct set the log name and the max size of log file.

**Parameters:**
* **logName**, name for log file
* **maxSizeBytes**, maximum size of log file, in bytes

> Example:
> ```java
> JoggerError j = new JoggerError("log_name", 1024000);
> ```

***

## Methods

### Log

#### `void writeLog(Exception exception)`
> `throws LockLogException`

This method print, on error log, the exception passed.
Implement _Jogger-Lock_. For more info [Jogger-Lock](https://github.com/d3v4s/jogger/wiki/Jogger-Lock).

**Exceptions:**
* **LockLogException**, exception thrown if the timeout for the lock expires

> Example:
> ```java
> JoggerError joggerError = new JoggerError();
> try {
>	// your code who can
>	// raise an exception
> } catch (Exception e) {
>	joggerError.writeLog(e);
> }
> ```

#### `void writeLog(String write)`

> Override [`void writeLog(String write)`](https://github.com/d3v4s/jogger/wiki/Class-Jogger#void-writelogstring-write)
of [Jogger](https://github.com/d3v4s/jogger/wiki/Class-Jogger)

This method is deprecated and not working. Use [`void writeLog(Exception exception)`](#void-writelogexception-exception).

***
