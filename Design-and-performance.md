## Framework performance

 **Achilles** relies on the **Hector** library for the Thrift and the **Datastax** java driver for the CQL version as underlying technical stacks. Consequently, **Achilles** performance is closely bound to the performance of these libraries.

 The framework adds an overhead but it is negligible because the EntityManager implementation is stateless and only keeps meta data and pre-built DAOs for common operations.

 At runtime, frequently invoked methods will be JITed by the JVM so in the end the Java code overhead is tiny.

## Performance on common operations

### Load/Get Reference/Refresh

 Loading or refreshing an entity only requires 1 read in **Cassandra**, whatever the number of columns to be fetched. This is achieved using slice query.

**Performance: O(1)**

### Persist

 Persisting a transient entity is more costly than reading. There will be _p_ writes if the entity has _p_ persistent fields.

 If the entity has a persistent collection or map, there will be _s_ additional writes, _s_ being the size of the collection/map

**Performance : O(p + s)**
* p = number of persistent fields
* s = total size of all persistent collections/maps

Fortunately, all the writes are batched internally by **Achilles** using batch mutations so in the end, there is only 1 request sent to **Cassandra** ( **but still _n+s_ writes on Cassandra side** )

### Merge

 Merge operation performance depends on the dirty state of the entity. There more the entity is dirty, the more write requests will be required.

 Worst, if a collection or map is dirty, the old collection/map is removed before written back again. There will be _s_ removals followed by _s_ insertions

**Performance : O(d + 2c)**
* d = number of **dirty** fields
* s = total size of all **dirty** collections/maps  

Again, similar to persist, merge operation benefits from batch mutation too. Ultimately there will be only 1 request sent to **Cassandra**

### Remove

 Remove operation performance depends strongly on the entity persistent fields. Since **Cassandra** support _remove_ operation taking only a row key and column family name as argument, it is quite easy to remove an entire row.

 However, if the entity contains **WideMap** structures or **Counter** fields, additional removals are required to delete the related wide row/counter column.


**Performance : O(w + c)** 
* w = number of **WideMap** fields in the entity
* c = number of **Counter** fields in the entity

<br/>
## Performance on WideMap API

* Unitary insert : **O(1)**
* Find by range : **O(1)**
* Iterator : **O(m / b)**
    * m = total number of **matching** columns
    * b = size of iterator **batch**
* Removal by key : **O(1)**
* Removal by range : O(2m)
    * m = total number of **matching** columns,     

<br/>
## Performance on Counter

 All operations on **Counter** API is of **O(1)** since there is nothing such as slice query on simple counter.

<br/>
## Performance on Counter WideMap