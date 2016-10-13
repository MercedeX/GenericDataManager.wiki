## Internal Tables for DbContext

In the previous versions **ThreadMap4Items&lt;TKey, TValue&gt;** was used by the data manager to keep track of the DbContext and the threads for which they are created. It is implemented as a regular dictionary with a  **ReaderWriterLockSlim** for concurrency control. The legacy data manager used managed thread id as the key to track the DbContext. This structure was scanned periodically (using the System.Timers.Timer) to scan for the removable DbContext entries. 

With the newer Data manager **IContextMap** interface rather than a fixed class is used. Currently **ContextMap** is the only available implementation for IContextMap. This implementation uses **ConcurrentDictionary&lt;&gt;** with the managedthreadId as the key for a pair of [Thread, DbContext] as the value. In this way the queries such as verifying if the thread for which the DbContext was created is still working or dead can be executed. Although this implementation turns out to be a bit slower than the previously used ThreadMa&lt;&gt; in some very particular unit tests where either too frequently a request is made or if the cleaner scans it too often (by setting a smaller value in the policy), this requires lesser maintenance that the ThreadMap.  

Since from version 2.0 the data manager is not directly dependent on the ContextMap class, there will be other implementations for IContextMap in future that can be used by setting some parameter in policy.
  

  
