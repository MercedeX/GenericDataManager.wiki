A feature of Generic Data manager is the auto cleanup of DbContext objects & taking care of the connections that are opened. This has been done using the System.Timers.Timer which sends periodic signals, ticks as some may call, that are used to scan the connections periodically and removing them where necessary. For desktop applications and windows service this technique works fine. However things goes awry in web applications. In ASP.NET the application is alive as long as it is serving a request. Once it is done and the response is sent the web app is as good as dead. So timers do not work as expected and no signals are received if the application has been idle for a while resulting in a pile of open connections that are waiting to be closed on the next timer signal. _Timers are actually not recommended in ASP.NET applications as they are only "alive" when the requests are being made. If no requests are made for the web app, there is no grantee for periodic signals._

## How it works
This is changed from version 2.0. The timers are no longer used for periodic scaning of the connections. Instead, the task is delegated to the cleaner, a demon thread that runs with a low priority. When it is time for cleaning, it scans the list of DbContext objects, collects the connections that need to be disposed and deals with them. As it is a separate thread so it works perfectly in the ASP.NET even when the app is not serving any requests. When you dispose the data manager, the cleaner cleans all the remaining connections.

## Cleaning Strategies
There are 4 cleaning strategies introduced for the cleaner:
* **DoNothing**: The cleaner will really do nothing!!! This is added to make it easier to debug your applications. Opened connections are only closed when you dispose the manager. Once you are ready to deploy your application, replace it with any cleaning strategy that suits your needs.
* **Destroy When Not In Use**: Cleaner will actually check the number of repositories that are still using the DbContext. If there are no repositories active, the cleaner will remove the DbContext objects. This is also the default strategy if you do not specify one in the policy.
* **Least recently used**: Cleaner will actually check the how long some DbContext has not been used. If they haven't been used for a long time (You can specify a "minimum age" until which the cleaner will not consider the DbContext). Chances are that they will not be used and if there are repositories using the context, they might not have been disposed properly.

## Properties affecting Cleaner 
You can control how often the cleaner will do its job by specifying the following properties
* **HeartBeat** property which needs a TimeSpan object. This specifies how often the cleaner should scan the DbContext list.
* **PeriodicDisposalStrategy** The strategy for periodic disposal of DbContext can be specified here. If you do not specify , the Destroy When Not in Use will be used.

