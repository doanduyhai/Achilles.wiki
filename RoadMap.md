Next features in the pipe:

1. Group TTL, ConsistencyLevel and Timestamp in an `Option` object to be passed to `persist()` and `merge()`, reducing method signature. Also provide an `OptionBuilder` 

2. Add support for interceptors upon events:
    * PrePersist 
    * PostPersist
    * PreUpdate 
    * PostUpdate
    * PreRemove 
    * PostRemove 
    * PostLoad

 Interceptors can be declared using dedicated JPA annotations @EntityListeners. Internal callbacks can use corresponding JPA annotations (`@PrePersist`,`@PostPersist`...)

3. Add support for bean validation (JSR-303). A bean validator is just a special entity interceptor on `@PrePersist` and `@PreUpdate` events

4. Add support for secondary index with new annotation `@Index`

5. Provide asynchronous executions for all operations with the CQL implementation

6. Add support for Cassandra notifications when available in java driver core
