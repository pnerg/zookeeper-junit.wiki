## The ZKFactory
The _ZKFactory_ is the starting point.  
It's used to create [instances](Instance) of the ZooKeeper server.  
The factory builds on the builder pattern principle, that is you provide only the set of parameters/configuration you deem necessary.   

### Creating a factory instance
It all starts with the _apply_ method to create a factory instance.
```java
ZKFactory factory = ZKFactory.apply();
```

### Give me the simplest server of them all
The bare minimum needed to configure a ZooKeeper instance is pretty much just to create an instance of the _ZKFactory_ and then invoke _create_.
```java
ZKInstance instance = ZKFactory.apply().create();
```
Performing the above operation will create a default configuration which in most cases will be just enough.  
Port allocation will be automatically managed and all data files will be stored in the local _target_ directory that Maven uses.

### I want to override some configuration
If you have the need to override one or multiple of the default configuration settings then there's a number of _withXYZ_ settings that can be set on the factory before invoking _create_.  
Refer to the Java Doc of the _ZKFactory_ for details on these settings.
```java
ZKInstance instance = ZKFactory.apply()
 .withMaxClientConnections(20)
 .withPort(6969)
 .withRootDir(new File("some-other-path"))
 .create();		
```