These are UnitOfWork related interfaces. When you call the Repository you can obtain anyone of them. It is a good practice to Dispose() them when you are not using it so that they can be removed and associated connection may be closed.

_from version 2, that is no longer necessary. please refer to the [cleaning strategies](https://github.com/MercedeX/GenericDataManager/wiki/Cleaner) to get more information about it._ 

## IEntityWriter
Provides functions that change the state of the database by adding, changing or removing the data. IEntityWriter can be obtained by manager.Repository.GetWriter<TEntity>() 

### Single Record Commands
| Functions              |  Notes                           |
|:-----------------------|:---------------------------------|
| Add(TEntity)           | Adds an entitiy to the database  | 
| Delete(TEntity expr)   | Deletes an entitiy from the database|   
| Update(TEntity arg)    | Updates an entitiy into the database  |   


### Bulk Commands
| Functions |     Notes    |
|:----------|:-------------|
| Add(IEnumerable&lt;TEntity&gt; list) | Adds a list of entities to the database | 
| Update(IEnumerable&lt;TEntity&gt; list) | Updates a list of entities in the database | 
| Delete(IEnumerable&lt;TEntity&gt; list) | Deletes  a list of entities from the database | 


### Bulk Commands LINQ based
| Functions |     Notes    |
|:----------|:-------------|
| Update(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr, Action&lt;TEntity&gt; statement) | Specify a linq expression and an action, the function is equivalent to Update - Where |   
| Delete(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr) | Deletes entities from  the database that match the expression you specify|


## IEntityReader
Provides the functionality to query the data so you cannot make any calls that may change the data. To obtain this interface, call the manager.Repostiroy.GetReader<TEntity>()

|Functions	|Returns |Notes   	|
|---	|---	|---	|
|Exists(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr) | bool | true if at least 1 entity satisfies the expression	|
|All(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr) | IQueryable<TEntity>| Linq Where() eqvivalent 	|
|Count(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr)|long |Linq Count() with expression speciying the criteria |   
|One(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr) | TEntity| returns a single record, if there are many then only the first one of the list|

## IEntityReaderWriter: IEntityReader, IEntityWriter
It provides you all the functions of IEntityReader and IEntityWriter. It can be obtained by calling manager.Repository.Get<TEntity>()

##ISqlDirect
It provides the same old ADO.NET commands. This interface can be obtained by calling manager.Repository.Sql()

|Functions	|Returns |Notes   	|
|---	|---	|---	|
|ExecuteScalar&lt;T&gt;(string sql, Dictionary&lt;string, object&gt; args = null)| T | Provides the Execute scalar functionality and returns the properly typecast result. Provide the sql statement and arguments, if any|
|ExecuteNonQuery(string sql, Dictionary&lt;string, object&gt; args = null)| none| Executes your sql statement that doe snot return any result|
|ExecuteReader(string sql, Dictionary&lt;string, object&gt; args = null)| IDataReader| provides you the Data Reader that you can use to to get the rows. Need an sql statement and arguments, if any|
|GetNumber(string sequenceName)| long| If you have a sequence, provide it the name and it returns you the next number| 
