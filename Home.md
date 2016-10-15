[![1475334088_database.png](https://s15.postimg.org/e3e6com23/1475334088_database.png)](https://postimg.org/image/vgogrjhd3/)

**Generic Data Manager** is an effort to create a mechanism to provide thread safe IUnitOfWork repositories tailored for your entities and takes care of all the plumbing of connection opening and disposing so that you can only concentrate on the application logic rather than the doing mundane tasks of connecting to database such as creating custom repositories for each entity, implementing thread safe mechanism for database calls, or spending your time fixing the issues that are result from mistakenly using wrong connection in wrong thread. 

Generic Data Manager takes care of all such tasks and you can really spend your time implementing actual business logic and rules and can increase your productivity. All you do is pass your plain old connection string (see [ConnectionStrings.com](www.connectionstrings.com)) and your Entity model name to the data manager and it provides you: 

- All repositories for all your entities
- provide you thread specific repositories
- Properly initialize and dispose them without any extra code
- In case of errors, it tries to give you the actual errors returned by the database.
- takes care of all the retrieval and saving of the data
- gives you a variety of ways to query,update or delete your data

So it gives you all the EntityFramework benefits without you using requiring the deep and intrinsic knowledge of EntityFramework. 

Please browse through the documentation to get more information. 