Version 2.0 is available as a [nuget package](https://www.nuget.org/packages/GenericDataManager/2.0.0.5-alpha) with alpha mode. 
____
_Currently the testing is in progress. A bug fix may require a code change that might affect the way it is used. So use it with care. Should you encounter any issue, please report it using the [issue tracker](https://github.com/MercedeX/GenericDataManager/issues)_

## New Features
* Policy based data manager is introduced which offers fine grain control
* DataManager from the older version is now termed as LegacyDataManager (no change in the exiting code required)
* The disposal of unused DbContext objects is performed by a separate demon thread "Cleaner" instead of timer.
* Execution policy is introduced which can be used to control the various aspects of the Data manager
* Repository is introduced, which offers **Readers**, **Writers**, **ReadersWriters** for UnitOfWork and **Sql** for old ADO.NET calls
* New functions **Add(List<>)** and **Update(List<>)** have been introduced.

## Important
From version 2 and onward, there will be no support for EF5. EntityFramework team made many changes from EF5 to EF6 most notably of namespace chnages and Entity object change which used to reside in System.Data.Entity and now is a part of EntityFramework. It has becomes difficult to maintain separate code to support both the verisons. If you are using this library, It is recomended that you should upgrade your entity framework references from version 5 to version 6 or later. It will give performance benefits and better stability. There are a few bug fixes made specifically for EF5, the most notorious of which was the closing of DbConnection whenever the DbContext.SaveChanges() is called causing the later queries fail. This behavior is changed in EF6 as it keeps the connection open. The library dynamically checks which version of entityframework is in use and appropiately checks the connection, opening it if it is closed. 

The transactions are also not supported until version 6. There have been some requests for transactions also but it is very cumbersome in EF5 as it has no direct transaction support and adding it cause more issues than the problems it could solve. Currently the library does not provide any support for the transactions but as the move to EF6 has been made, it will be there in future versions.

If you are using the GenericDataManager for the first time, it is recommended to use the Policy based DataManager instead of Legacy Data Manager with default policy. If you need to alter its behavior, you can make changes in the policy object passed to its constructor.