These are UnitOfWork related interfaces. When you call the Repository you can obtain anyone of them. It is a good practice to Dispose() them when you are not using it so that they can be removed and associated connection may be closed.

_from version 2, please refer to the [cleaner documentation](https://github.com/MercedeX/GenericDataManager/wiki/Cleaner) to see how they should be disposed off by the Data Manager._ 

## IEntityWriter
Provides functions that change the state of the database by adding, changing or removing the data.
*Currently the data manager does not provide any implementation for this interface. See IEntityReaderWriter below*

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


### Bulk Commands LINQ based
| Functions |     Notes    |
|:----------|:-------------|
| Update(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr, Action&lt;TEntity&gt; statement) | Specify a linq expression and an action, the function is equivalent to Update - Where |   
| Delete(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr) | Deletes entities from  the database that match the expression you specify|


## IEntityReader
Provies queries that do not change the state of the database, that is, provides functions that only retrieve data but cannot alter it. *Currently the data manager does not provide any implementation for this interface. See IEntityReaderWriter below*
`Queries`

|Functions	|Returns |Notes   	|
|---	|---	|---	|
|Exists(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr) | bool | true if at least 1 entity satisfies the expression	|
|All(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr) | IQueryable<TEntity>| Linq Where() eqvivalent 	|
|Count(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr)|long |Linq Count() with expression speciying the criteria |   
|One(Expression&lt;Func&lt;TEntity, bool&gt;&gt; expr) | TEntity| returns a single record, if there are many then only the first one of the list|

## IEntityReaderWriter: IEntityReader, IEntityWriter
The data manager returns only this interface implementation so you get all the queries and commands mentioned above. Separate reader and writer interface implementations are planned for future versions so stay tuned. 
