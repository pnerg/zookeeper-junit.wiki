## The Connection
Using the [ZKInstance](Instance) you can create a connection to your test ZooKeeper server.  
The _CloseableZooKeeper_ class extends the standard _ZooKeeper_ connection class with the _Closeable_ interface. 
This is to be able to use it in try-with-resources clauses.  
It also provides some convenience methods usable for performing asserts during testing.  
Refer to the Java Doc for a full list of methods and also down on this page for some examples.

### Try-with-resources
Since the _CloseableZooKeeper_ implements _Closeable_ it can be used in try-with-resources clauses automatically managing closing the connection once used to make sure no connections are leaked during testing.

```java
ZKInstance instance = ...
try(CloseableZooKeeper zookeeper = instance.connect().get()) {
 //your code goes here			
}
```
### Deleting a path
This allows you to either delete a single node or recursively delete an entire sub-tree of data.  
Deleting a single path is done by using the _delete_ operation.  
This will fail in case the path has children or there's no connection to ZooKeeper.  
```java
CloseableZooKeeper zookeeper = ...
Try<Unit> result = zookeeper.delete("/some-path")
```
The more brute variant is to perform a recursive delete of an entire sub-tree.  
The method _deleteRecursively_ will recursively go through the entire path and delete all nodes one-by-one.  
```java
CloseableZooKeeper zookeeper = ...
Try<Unit> result = zookeeper.deleteRecursively("/some-path")
```

### Get children to a path
You can get hold of a stream containing the names of all children to a path using _getChildren_. 
This will fail if the path does not exist or there's no connection to ZooKeeper.   
```java
CloseableZooKeeper zookeeper = ...
Try<Stream<String>> children = zookeeper.getChildren("/some-path")
```

### Get data for a path
This provides the byte data for the node on the provided path.
This will fail if the path does not exist or there's no connection to ZooKeeper.   
```java
CloseableZooKeeper zookeeper = ...
Try<byte[]> data = zookeeper.getData("/some-path")
```
### Verify existence of path
Returns the existence of the provided path.  
This will fail if there's no connection to ZooKeeper.   
```java
CloseableZooKeeper zookeeper = ...
Try<Boolean> exists = zookeeper.exists("/some-path")
```