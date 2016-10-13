# Cleaner
## Motivation
In previous version the cleaning is performed using a timer. It was okay as long as the app is a desktop based. As soon as it is used in web application, the timer signals are not received timely and sometimes not received at all. This caused the connections to pile up and are only disposed when a request is made to a page. _Timers are actually not recommended in ASP.NET applications as they are only "alive" when the requests are being made. If no requests are made for a long time web apps are as good as dead._

## How it works
From this version (2.0), a demon thread "Demon: GenericDataManager Cleaner" is introduced. It is a separate background thread with low priority. When it is time for cleaning, it scans the list of DbContext objects that can be disposed. Once it identifies the disposable ones, it will dispose then and removing their entry from the list. As it is a separate thread so  it works perfectly in the ASP.NET also even if the requests are not made frequently. When the DataManager is disposed, it instructs the cleaner to dispose off all the DbContext objects. 

## Cleaning Strategies
There are 4 cleaning strategies introduced for the cleaner:
* **DoNothing**: The cleaner will really do nothing!!! It is added for debugging of your applications so that the context will remain available until the data manager is disposed. At that time all the contexts are disposed off by the cleaner. 
* **Destroy with thread**: Cleaner will actually check the threads for which which the DbContext objects were created. If the threads are no longer alive, the cleaner will remove the DbContext objects.
* **Destroy When Not In Use**: Cleaner will actually check the number of repositories that are still using the DbContext. If there are no repositories active, the cleaner will remove the DbContext objects. This is also the default strategy if you do not specify one in the policy.
* **Least recently used**: Cleaner will actually check the how long some DbContext has not been used. If they haven't been used for a long time (You can specify a "minimum age" until which the cleaner will not consider the DbContext). Chances are that they will not be used and if there are repositories using the context, they might not have been disposed properly.

## Properties affecting Cleaner 
You can control how often the cleaner will do its job by specifying the following properties
* **HeartBeat** property which needs a TimeSpan object. This specifies how often the cleaner should scan the DbContext list.
* **PeriodicDisposalStrategy** The strategy for periodic disposal of DbContext can be specified here. If you do not specify , the Destroy When Not in Use will be used.

