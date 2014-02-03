Next features in the pipe are :

* Implement lightweight transactions using Options

* Add probabilistic request tracing & per column family request tracing client side (expose by JMX the config at runtime ?)

* Rework on collection & map dirty check to update only added/removed/modified elements

* Add Named queries and named variables for binding. Add **`@Query`** syntax on repository interfaces to define query methods à-la Spring Data (http://static.springsource.org/spring-data/data-jpa/docs/current/reference/html/jpa.repositories.html#jpa.named-parameters)

* Allow inheritance entity mapping with discriminator column

* Provide asynchronous executions for all operations with the CQL implementation

* Allow list of partition keys in slice queries (to be translate into `IN(?)` clause in **CQL3**

* Add support for Cassandra custom type (target **Cassandra 2.1**)