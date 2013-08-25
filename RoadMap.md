Next features in the pipe:

1. Allow reverse ordering for clustering components, probably introducing an extra attribute on hte `@Order` annotation

2. Allow inheritance entity mapping

3. Add support for interceptors upon events:
    * PrePersist 
    * PostPersist
    * PreUpdate 
    * PostUpdate
    * PreRemove 
    * PostRemove 
    * PostLoad

 Interceptors can be declared using dedicated JPA annotations @EntityListeners. Internal callbacks can use corresponding JPA annotations (`@PrePersist`,`@PostPersist`...)

4. Add support for bean validation (JSR-303). A bean validator is just a special entity interceptor on `@PrePersist` and `@PreUpdate` events

5. Add Named queries and named variables for binding. Add `@Query` syntax on repository interfaces to define query methods à-la Spring Data (http://static.springsource.org/spring-data/data-jpa/docs/current/reference/html/jpa.repositories.html#jpa.named-parameters)

6. Add support for secondary index with new annotation `@Index`

7. Provide asynchronous executions for all operations with the CQL implementation

8. Add support for Cassandra notifications when available in java driver core
