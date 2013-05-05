Upon invocation of `load()` or `find()/getReference()` on the EntityManager, **Achilles** will fetch the entity with eager columns from **Cassandra** using a slice query.

Eager fields are:

 * fields not annotated with **@Lazy**
 * fields not annotated with **@JoinColumn**
 * fields not of **WideMap** type
 * fields not of **Counter** type

