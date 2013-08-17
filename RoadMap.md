Next features in the pipe:

1. Group TTL, ConsistencyLevel and Timestamp in an `Option` object to be passed to `persist()` and `merge()`, reducing method signature. Also provide an `OptionBuilder` 

2. Improve `initialize()` method to populate target object with a `CounterImpl` instance. Useful for JSON serialization when used in conjunction with `unwrap()`

3. Allow inheritance entity mapping

4. Add support for interceptors upon events:
    * PrePersist 
    * PostPersist
    * PreUpdate 
    * PostUpdate
    * PreRemove 
    * PostRemove 
    * PostLoad

 Interceptors can be declared using dedicated JPA annotations @EntityListeners. Internal callbacks can use corresponding JPA annotations (`@PrePersist`,`@PostPersist`...)

5. Add support for bean validation (JSR-303). A bean validator is just a special entity interceptor on `@PrePersist` and `@PreUpdate` events

6. Add Named queries and named variables for binding. Add `@Query` syntax on repository interfaces to define query methods à-la Spring Data (http://static.springsource.org/spring-data/data-jpa/docs/current/reference/html/jpa.repositories.html#jpa.named-parameters)

7. Add support for secondary index with new annotation `@Index`

8. Provide asynchronous executions for all operations with the CQL implementation

9. Add support for Cassandra notifications when available in java driver core
