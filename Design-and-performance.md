## Framework performance

 **Achilles** relies on the **Hector** library for the Thrift and the **Datastax** java driver for the CQL version as underlying technical stacks. Consequently, **Achilles** performance is closely bound to the performance of these libraries.

 The framework adds an overhead but it is negligible because the EntityManager implementation is stateless and only keeps meta data and pre-built DAOs for common operations.

 At runtime, frequently invoked methods will be JITed by the JVM so in the end the Java code overhead is tiny.

## Performance on common operations

### Load/Get Reference/Refresh

 Loading or refreshing an entity only requires 1 read in **Cassandra**, whatever the number of columns to be fetched. This is achieved using slice query.

**Performance: O(1)**

### Persist

 Persisting a transient entity is more costly than reading. There will be _n_ writes if the entity has _n_ persistent fields.

 If the entity has a persistent collection or map, there will be _m_ additional writes, _m_ being the cardinality of the collection/map

**Performance : O(n + m)**
* n = number of persistent fields
* m = total cardinality of all persistent collections/maps

Fortunately, all the writes are batched internally by **Achilles** using batch mutations so in the end, there is only 1 request sent to **Cassandra** ( **but still _n+m_ writes on Cassandra side** )

### Merge

 Merge operation performance depends on the dirty state of the entity. There more the entity is dirty, the more write requests will be required.

 Worst, if a collection or map is dirty, the old collection/map is removed before written back again. There will be _m_ removals followed by _m_ insertions

**Performance : O(n + 2m)**
* n = number of dirty fields
* m = total cardinality of all dirty collections/maps  

Again, similar to persist, merge operation benefits from batch mutation too. Ultimately there will be only 1 request sent to **Cassandra**

### Remove

 Remove operation is as performant as the persist operation. Since **Cassandra** support _remove_ operation taking only a row key and column family name as argument, it is quite easy to remove an entire row.

 However, if the entity contains **WideMap** structure, an additional remove is required to delete the related wide row.


**Performance : O(n)** 
* n = number of **WideMap** fields in the entity




