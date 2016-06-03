## The Instance
The _ZKInstance_ acts as a representation of a ZooKeeper server and its life-cycle.  
It's used to start/stop/destroy and possibly re-start a server.  

Many of the methods return types of a more functional nature (_Option_, _Try_, _Future_).  
These types might look confusing at a first glance, have a peek at the [references](References) for further details on how to use these.

### Starting the server
Once the instance has been create using the [factory](Factory) it needs to be started.  
The _start_ method starts the ZooKeeper server using the properties set from the factory.  
The method returns a [Future](https://github.com/pnerg/java-scala-util/wiki/Future) which will be completed when the server has started.  

```java
Future<Unit> future = instance.start();
```
### Stopping the server
The _stop_ method stops the running ZooKeeper server.  
Just as the _start_ method this returns a [Future](https://github.com/pnerg/java-scala-util/wiki/Future) which will be completed once the server is stopped.
```java
Future<Unit> future = instance.stop();
```
Should it be desired the server can be re-started using the _start_ method.  
Any previously stored data is retained.

### Destroying the server
The _destroy_ method both stops the server and removes all data files.  
This means that if the _start_ method is invoked after _destroy_ then a blank ZooKeeper instance is started. 
This can be useful if one wants to clean state between test cases.  
Just as the _start_/_stop_ methods this returns a [Future](https://github.com/pnerg/java-scala-util/wiki/Future) which will be completed once the server is stopped.

### Accessing server properties
The _ZKInstance_ provides access to certain runtime features such as:  
Accessing the port the server listens to:
```java
ZKInstance instance = ...
Option<Integer> port = instance.port();
```
Or the connect string used to connect to the server: 
```java
ZKInstance instance = ...
Option<String> connectString = instance.connectString();
```

### Getting a connection to the server
Using the _ZKInstance_ you can obtain a connection to the running ZooKeeper server.  
Invoking the method _connect_ you will be provided with a _Try_ (possibly) containing a [CloseableZooKeeper](Connection).  
The reason for the _Try_ is that you might fail to connect to the server, due to it not running or hitting the limit for max client connections.

```java
ZKInstance instance = ...
Try<CloseableZooKeeper> t = instance.connect()
```
Refer to the page on [CloseableZooKeeper](Connection) for further details what it can be used for.