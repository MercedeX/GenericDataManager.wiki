### Release Notes for version 1.5.5
- Fixed: sometimes the QuickLock is already in locked state on creation from worker threads 
- Fixed: "Cannot start a new transaction" on DbContext when multiple threads are involved
- Fixed: "There is already an open DataReader" when one thread is iterating over a list and other threads try to access
- Fixed: DataManager correctly keeps track of DbContexts with the threads 
- Changed: DataManager uses ConnectionParameters struct for initialization rather than multiple parameters 
- Changed: DataManager throws AggregateException once when disposing off the DbContexts rather than stopping at the 1st exception 
- Fixed: multiple threads can simaltaneously access database without locking each other often and throwing TimeoutExpired exception