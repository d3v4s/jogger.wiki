# Jogger-Lock

Jogger-Lock is the implementation of `java.util.concurrent.locks.ReentrantLock` class,
on the Jogger library.  
With this feature you can lock the log file automatically or implement your lock with
the override of methods `tryLock()` and `tryUnlock()` of [Jogger](https://github.com/d3v4s/jogger/wiki/Class-Jogger) class.

## Use it

To use this function, just activate the lock with the function `setLock(true)`
of the class [Jogger](https://github.com/d3v4s/jogger/wiki/Class-Jogger).
Automatically the write and read methods, check if the log file is
locked, and if the file is free then lock it and start with the operation.

The method `tryLock()` throws the [LockLogException](https://github.com/d3v4s/jogger/wiki/Exceptions#logfileexception),
if the timeout expire.

> Example:
> ```java
> Jogger jogger = new Jogger();
> jogger.setLock(true);
> // now the writer method use Jogger-Lock
> jogger.writeLog("YEEEEEAAAAHH!!!");
> ```