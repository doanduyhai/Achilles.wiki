## Framework performance

 **Achilles** relies on the **Hector** library for the Thrift and the **Datastax** java driver for the CQL version as underlying technical stacks. Consequently, **Achilles** performance is closely bound to the performance of these libraries.

 The framework adds an overhead but it is negligible because the EntityManager implementation is stateless and only keeps meta data and pre-built DAOs for common operations.

 At runtime, frequently invoked methods will be JITed by the JVM so in the end the Java code overhead is tiny.

## Performance on common operations

### Load/Refresh

 

  