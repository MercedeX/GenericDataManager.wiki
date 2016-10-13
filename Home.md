# Planned for version 2.0

## New Features
* Policy based data manager is introduced which offers fine grain control
* DataManager from the older version is now termed as LegacyDataManager (no change in the exiting code required)
* The disposal of unused DbContext objects is performed by a separate demon thread "Cleaner" instead of timer.
* Execution policy is introduced which can be used to control the various aspects of the Data manager
* Repository is introduced, which offers **Readers**, **Writers**, **ReadersWriters** for UnitOfWork and **Sql** for old ADO.NET calls
* New functions **Add(List<>)** and **Update(List<>)** have been introduced.

## Important
From version 2 and onward, There will be no support for EF5. There are many changes from EF5 to EF6 and it becomes difficult to track the changes. It is recommended that if you are using the DataManager, please upgrade to EF6 or later as it will give performance benefits and better stability. There are a few bug fixes for EF5 the most notorious of which is the DbContext.SaveChanges() closes the DbConnection and then the later queries fail. This behavior is changed in EF6 as it keeps the connection open. There have been some requests for transactions also but it is very cumbersome in EF5 as it has no direct transaction support and the System transaction is to be used. Transactions are supported in EF6. 

If you are using the GenericDataManager for the first time, it is recommended to use the Policy based DataManager with default policy. You can alter the behavior by making changes in the policy object passed to its constructor. 
