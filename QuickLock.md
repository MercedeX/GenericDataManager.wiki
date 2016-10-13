### QuickLock
As a utility class, Quicklock provides extremely performant inter thread synchronization. You can use it instead of C#’s `lock` keyword which internally uses Monitor and try/catch/finally. It uses Interlocked.Exchange methods to provide the functionality. If the lock cannot be acquired for a certain time it throws the TimeoutException. Here is how you would use:

```csharp
var  qlock = new QuickLock(TimeSpan.FromSeconds(30));  //wait for 30 seconds after which throw exception
    int data = 20;  //our shared data

    private void FuncA()
    {
      for(int i =0; i<30; i++)
      {
      	 qlock.Lock();
         data = 20 + i;
         qlock.Unlock();
       }
    }
	 
    private void FuncB()
    {
      for(int i =0; i<30; i++)
      {
      	qlock.Lock();
      	data = 20%(i+1);
      	qlock.Unlock();
      }
    }
```
*I’m omitting the actual thread creation and stuff but it already gives you the idea of how to use it.*

***
## Changes in version 2
From version 2.0 and onward, the QuickLock will not throw the exception if it cannot acquire lock. This is done to avoid the exception handling mechanism which diminishes any performance gain obtained by using the QuickLock.  It either waits for the lock or returns false if it could not acquire lock. It also introduces a property IsLocked to check if the lock is available or is already held by some other thread.