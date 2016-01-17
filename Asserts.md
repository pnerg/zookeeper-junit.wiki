## Assert Extensions
Extensions to JUnit providing additional assertions.  
The principle is inspired by the Scala Test libraries and how one can mix in Traits to get new behavior in the test code.  
Java 8 introduced default methods in Interfaces providing much similar functionality as the Trait in Scala.  
It allows you as a programmer to write test classes and mix-in additional interfaces to get richer assert operations.  

### ZooKeeperAssert
The interface _ZooKeeperAssert_ allows you to mix-in behavior to perform assertions on data in ZooKeeper.  
E.g.
* Assert a path/znode exists
* Assert a path/znode does not exist

To view a full example on usage refer to the [TestPropertyDatabase](https://github.com/pnerg/zookeeper-junit/blob/master/src/test/java/zookeeperjunit/exampleapp/TestPropertyDatabase.java) example found in the source code.