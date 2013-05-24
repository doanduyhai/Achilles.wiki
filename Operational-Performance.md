## Achilles design

 **Achilles** relies on the **Hector** library for the Thrift and the **Datastax** java driver for the CQL version as underlying technical stacks. Consequently, **Achilles** performance is closely bound to the performance of these libraries.

 The framework adds an overhead but it is negligible because the EntityManager implementation is stateless and only keeps meta data and pre-built DAOs for common operations.

 At runtime, frequently invoked methods will be JITed by the JVM so in the end the Java code overhead is tiny.

## JPA operations performance

### Load/Refresh

 Loading or refreshing an entity only requires 1 read in **Cassandra**, whatever the number of columns to be fetched. This is achieved using slice query.

**Performance: O(1)**

### Get Reference
 
 Since there is no read from database until a getter is invoked, there is no performance cost for this operation.

**Performance: 0**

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

**Performance : O(d + s)**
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
## WideMap API performance 

* Unitary insert : **O(1)**
* Find by range : **O(1)**
* Iterator : **O(m / b)**
    * m = total number of **matching** columns
    * b = size of iterator **batch**
* Removal by key : **O(1)**
* Removal by range : **O(m)**
    * m = total number of **matching** columns   

<br/>
## Counter performance 

### Simple counters
 All operations on the **Counter** API are of **O(1)** since there is nothing such as slice query on simple counter.

### Counter WideMap

* Unitary insert : **O(1)**
* Find by range : **O(m)**
    * m = total number of **matching** columns
    * 1 query to fetch counter columns name and **m** requests to fetch individual counter value
* Iterator : **O(m)**
    * m = total number of **matching** columns
    * m/b queries to fetch counter columns name by batch of **b** elements, and **m** requests to fetch individual counter value
* Removal by key : **O(1)**
* Removal by range : **O(m)**
    * m = total number of **matching** columns  

### Cost of counter

 A special mention for **Counter** type in **Achilles**. **Increment/decrement are quite cheap but they can not be batched. Every update made on a counter will immediately hit the database**. You should keep it in mind when dealing with counters


<br/>
## Join columns performance
### Simple join column

* Get : **O(1)**
    * 1 request to read the join primary key and 1 slice query to fetch join entity
* Update/Insert with cascade: **O(p)**
    * p = number of persistent fields of the join entity
    * 1 request to insert join primary key and **p** requests to insert join entity persistent fields
* Update/Insert without cascade: **O(1)**
    * if **_"achilles.consistency.join.check"_** is turned on, 1 extra request is required to ensure that the join entity exists
* Deletion: **O(1)**

### Join collection/map

* Get : **O(1)**
    * 1 request to read the join primary keys and 1 **multiget slice query** to fetch join entities
* Update/Insert with cascade: **O(s * p)**
    * s = total size of the collection/map
    * p = number of persistent fields of the join entity
    * **s** requests to clean the collection/map. **s** requests to insert join primary keys and **p * s** requests to insert join entities persistent fields
* Update/Insert without cascade: **O(s)**
    * s = total size of the collection/map
    * if **_"achilles.consistency.join.check"_** is turned on, **s** extra requests are required to ensure that the join entities exist
* Deletion: **O(s)**
    * s = total size of the collection/map

### Join WideMap

* Unitary insert : **O(p)**
    * p = number of persistent fields of the join entity
    * 1 query to fetch join primary keys and **p** requests to insert join entity persistent fields
* Find by range : **O(1)**
    * 1 query to fetch join primary keys and 1 **multiget slice query** to fetch join entities
* Iterator : **O(m / b)**
    * m = total number of **matching** columns
    * b = size of iterator **batch**
    * **m/b** queries to fetch join primary keys by batch of **b** elements, and **m/b** **multiget slice query** to fetch join entities
* Removal by key : **O(1)**
* Removal by range : **O(m)**
    * m = total number of **matching** columns  


### Cost of joins

 As said earlier several times, join columns are expensive. Avoid them if you can denormalize and don't need updates on duplicated data or when update use cases are rare.