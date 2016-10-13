# ConnectionParameters

This structure is used to pass the information about the model and the connection string. 

```csharp
    public struct ConnectionParameters
    {
        public string connection;
        public string modelResource;
        public string provider;
        public TimeSpan delay;
    }
```

* connection: Specify the plain old connection string. Use [connectionstrings.com](https://www.connectionstrings.com/) to get the connection string for your database
* modelResource: Specify the model name. Do not use the model file name, in case it is different than the model name, or any extensions like csdl etc
* provider: The name of the provider like "System.Data.SqlClient" 
* delay: Specify a timespan that will be used as the delay for any blocking operations, for insatnce QuickLock. _This property will not be used by newer DataManager. Use ExecutionPolicy properties to specify delay_  