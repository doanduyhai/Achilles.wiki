Next features in the pipe are :

* Implement lightweight transactions using Options

* Add probabilistic request tracing & per column family request tracing client side (expose by JMX the config at runtime ?)

* Rework on collection & map dirty check to update only added/removed/modified elements

* Remove limitation on slice query with several clustering columns ([CASSANDRA-4851])

* Add support for custom type ([CASSANDRA-6561])

* Add support for secondary index on collection ([CASSANDRA-4511])

* Add support for secondary index on maps keys ([CASSANDRA-6383])

* Add Named queries and named variables for binding. Add **`@Query`** syntax on repository interfaces to define query methods à-la Spring Data (http://static.springsource.org/spring-data/data-jpa/docs/current/reference/html/jpa.repositories.html#jpa.named-parameters)

* Allow inheritance entity mapping with discriminator column

* Provide asynchronous executions for all operations with the CQL implementation

* Study integration of Java Rx (reactive extension) for Observable asynchronous pattern

* Allow list of partition keys in slice queries (to be translate into `IN(?)` clause in **CQL3**)



[CASSANDRA-4851]: https://issues.apache.org/jira/browse/CASSANDRA-4851
[CASSANDRA-6561]: https://issues.apache.org/jira/browse/CASSANDRA-6561
[CASSANDRA-4511]: https://issues.apache.org/jira/browse/CASSANDRA-4511
[CASSANDRA-6383]: https://issues.apache.org/jira/browse/CASSANDRA-6383