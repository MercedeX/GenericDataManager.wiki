## Execution Policy

Previously the data manager used to be a black monolithic mass from outer space that just gives you IUnitOfWork implementations for your entity with you having no knowledge or control over its working. The Legacy Data Manager behaves just that way as all the functionality is backed into it.  

From version 2, Execution policies are introduced that will be used to control the working and behavior of the Data Managers. This does not affect the legacy data manager which will continue to behave the same way. The new data manager DataManagerWithPolicy has been introduced that accepts a policy with which you can control its working and behavior.

|Property |Type|Purpose|
|---|---|---|
|PeriodicDisposalStrategy| Strategy| Use this property to specify how the cleaner should mark the DbContext fro disposal during periodic scanning of the table|
| HeartBeat  |  TimeSpan |  Use this property to specify how often the cleaner should scan the DbContext table|
| MinimumAge |  TimeSpan |  Specify the minimum duration after which the context would be considered as old or least recently used. This property is used only when the DisposeLeastRecentlyUsed is specified as the strategy|
| DisposalWait |  TimeSpan | NA |
| FinalDisposalBehaviour| ManagerDisposalStrategy| Specify if to raise exception if it dispose the connections when the DataManager is disposed. This setting is used by the cleaner and affects how it behaves when it disposes off the DbContext when the manager is disposed.|

#### Settings for PeriodicDisposalStrategy
- **DoNothing**: Does not dispose of any context. useful for debugging.
- **DisposeWhenNotInUse**: Assumes if the repositories are not disposed they might be used later. Disposes only if there are no repositories for DbContext. If you forget to dispose repositories that you used, they will remain there until the cleaner is closed by the manager which only happens when the manager is disposed.
- **DisposeLeastRecentlyUsed**: Assumes that if the repository has not been used, chances are that it will not be used only exist as a ghost repository. So it only take sinto account how long a DbContext has not been used. uses MinimumAge to compare the age of DbContext. 
- **DisposeWithThread**: Assumes that if the thread is dead for which the DbContext was created, so are the repositories that used it. Takes only the Thread.IsAlive property into account. _Be careful when using this setting inside ASP.NET because the threads used to invoke your web app are owned and managed by IIS. If a thread is not destroyed by IIS the DbContext will remain there even though that thread is no longer in use by your application_ 


#### Settings for FinalDisposalBehaviour
* **Default**: Same as DisposeButThrowIfInUse. This is the default if you do not specify any. 
* **DisposeButThrowIfInUse**: It closes the connections but throws an AggregateException if the connections seem to be in use. 
* **DisposeSilentlyEvenIfInUse**: It closes the connections but does not raise any exception if the connections seem to be in use.