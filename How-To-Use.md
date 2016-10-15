There are 4 simple steps you need to follow:

## 1. Install it
There are 3 ways in which you can add the Generic DataManager to your project:

 - Use the nuget package [GenericDataManager](https://www.nuget.org/packages/GenericDataManager) to install
 - Use the command `PM> Install-Package GenericDataManager` from package console
 - Download the source I have placed here and compile it yourself *(if you have a lot of free time :) )*

and add the following 3 necessary using  clauses.

```csharp
using GenericDataManager;
using GenericDataManager.Common;
using GenericDataManager.Interfaces;
```

## 2. Create it
Simple threaded app or multi threaded, you have to create a data manager first. You should have only one data manager in your application.

```csharp
 // See! no convoluted connection string "metadata=res://*/MyModel.csdl|res://*/MyModel.ssdl|res://*/MyModel.msl;provider ....."
 var connection = new ConnectionParameters(
 			"Server=myServer; Database=myDataBase; User Id=myuserName; Password=myPassword;",   
			"MyModel"
		      );   // no csdl or similar extension
 var policy = new ExecutionPolicy();    // Use the default policy	

 var manager = new DataManagerWithPolicy(connection, policy) as IDataRepositoryProvider; 
   
```

## 3. Use it
Once you have created your data manager, you can start using it
```csharp
            
   // Suppose you have an Entity Person. Here's how you would use it
   using(var repository = manager.Repository.Get<Person>())
   {
      Console.WriteLine($"There are {repository.Count(x=>x.Age==20)} persons who are 20 years old");

      //Now update all of them with a comment. note that you are not iterating over a list of persons
      repository.Update(x=>x.Age==20, x=>x.Notes = "We got ya");

      //Delete all below 10. See! you only supply the predicate and tell it what to do. Functional style Eh?
      repository.Delete(x=>x.Age=<10);
             
   } // as soon as Dispose is called on repository the DataManager will take care of the rest. 
```

## 4. Dispose it
Once you are done using it, call the Dispose() of **IDataRepositoryProvider** implemented by data manager. 