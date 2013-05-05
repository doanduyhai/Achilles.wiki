Upon invocation of `load()` or `find()/getReference()` on the EntityManager, **Achilles** will fetch the entity with eager columns from **Cassandra** using a slice query.

Lazy fields are:

 * fields annotated with **@Lazy**
 * fields annotated with **@JoinColumn**
 * fields of **WideMap** type
 * fields of **Counter** type

Collection and maps, if configured as eager, will be fetched **entirely** in memory.

It is not possible to force eager fetching on join columns because the **Cassandra** data model and engine does not support **join** operations. The join feature offered by **Achilles** is entirely implemented on the framework side.

Furthermore, for proxy types like **WideMap** and **Counter**, it is not sensible to force eager fetching because they are lazy by design
 
