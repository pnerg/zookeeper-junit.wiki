## The Connection
Using the [ZKInstance](Instance) you can create a connection to your test ZooKeeper server.  
The _ZKInstance_ class extends the standard _ZooKeeper_ connection class with the _Closeable_ interface. 
This is to be able to use it in try-with-resources clauses.  
It also provides some convenience methods usable for performing asserts during testing.

### Try-with-resources
Since the _ZKInstance_ implements _Closeable_ it can be used in try-with-resources clauses automatically managing closing the connection once used to make sure no connections are leaked during testing.

```java
ZKInstance instance = ...
try(CloseableZooKeeper zookeeper = instance.connect().get()) {
 //your code goes here			
}
```