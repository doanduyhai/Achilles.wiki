 In addition to the JPA mapping and operations, **Achilles** introduces a new **WideMap** API that reflects the way **Cassandra** handles wide rows.

## Design

 A **WideMap** is a public interface that exposes the following methods:

```java
// Insert operations
public void insert(K key, V value, int ttl);

public void insert(K key, V value);
	
	
// Find operations
public V get(K key);

// Find KeyValue
public List<KeyValue<K, V>> find(K start, K end, int count);
public List<KeyValue<K, V>> findBoundsExclusive(K start, K end, int count);
public List<KeyValue<K, V>> findReverse(K start, K end, int count);
public List<KeyValue<K, V>> findReverseBoundsExclusive(K start, K end, int count);
public List<KeyValue<K, V>> find(K start, K end, int count,BoundingMode bounds, OrderingMode ordering);
public KeyValue<K, V> findFirst();
public List<KeyValue<K, V>> findFirst(int count);
public KeyValue<K, V> findLast();
public List<KeyValue<K, V>> findLast(int count);

// Find Value
public List<V> findValues(K start, K end, int count);
public List<V> findBoundsExclusiveValues(K start, K end, int count);
public List<V> findReverseValues(K start, K end, int count);
public List<V> findReverseBoundsExclusiveValues(K start, K end, int count);
public List<V> findValues(K start, K end, int count,BoundingMode bounds, OrderingMode ordering);
public V findFirstValue();
public List<V> findFirstValues(int count);
public V findLastValue();
public List<V> findLastValues(int count);

// Find Key
public List<K> findKeys(K start, K end, int count);
public List<K> findBoundsExclusiveKeys(K start, K end, int count);
public List<K> findReverseKeys(K start, K end, int count);
public List<K> findReverseBoundsExclusiveKeys(K start, K end, int count);
public List<K> findKeys(K start, K end, int count,BoundingMode bounds, OrderingMode ordering);
public K findFirstKey();
public List<K> findFirstKeys(int count);
public K findLastKey();
public List<K> findLastKeys(int count);
	
// Iterator
public KeyValueIterator<K, V> iterator(K start, K end, int count);
public KeyValueIterator<K, V> iteratorBoundsExclusive(K start, K end, int count);
public KeyValueIterator<K, V> iteratorReverse(K start, K end, int count);
public KeyValueIterator<K, V> iteratorReverseBoundsExclusive(K start, K end, int count);
public KeyValueIterator<K, V> iterator(K start, K end, int count,BoundingMode bounds, OrderingMode ordering);

			
// Remove operations		
public void remove(K key);
public void remove(K start, K end);
public void removeBoundsExclusive(K start, K end);
public void remove(K start, K end, BoundingMode bounds);
public void removeFirst();
public void removeFirst(int count);
public void removeLast();
public void removeLast(int count);	
```

 The **WideMap** API allows you to insert, retrieve and remove value, by range or not. Unlike **Cassandra** slice query, you can define **inclusive** or **exclusive bounds** for range queries and range deletions. This is achieved by the heavy usage of **Composite** type.

 The API also offers some convenient methods like `findFirst()` or `findLast()` to save you the hassle of defining a slice query with count=1.
 
 The API also provides `findValuesXXX()` and `findKeysXXX()` methods to get only values or keys. The performance is identical to the `find()` methods since **Achilles** still fetch all the data in the background but only return keys or values.

 Internally, **Achilles** will create a wide row column family to support the persistence of the **WideMap** structure. For a **WideMap\<K,V\>** field from an entity with primary key type **ID**, the wide row definition is:

* key validation class: ID
* comparator type: Composite(K)
* validation class: V

Example:

```java
@Table(name="users")
public class UserEntity implements Serializable {
	
	...
	@Id
	private Long id;
	
	...
	
	@Column(table="user_tweets")
	private WideMap<UUID,String> userTweets;

}
```

 For the above entity, in addition of the column family _users_ to support the persistence of the entity, **Achilles** will create the following wide row:

```text
    create column family user_tweets
        with key_validation_class = LongType
        and comparator = 'CompositeType(UUIDType)'
        and default_validation_class = UTF8Type
```

<br/>
## WideMap Operations

### Insertion

 The API exposes 2 methods for insertion:

* insert(K key, V value)
* insert(K key, V value, int ttl)

 The insertion  is immediately flushed to **Cassandra** unless it is done in a batch session (see **[Batch Mode]**)

### Search 

 As mentioned above, the API offers many convenient methods to perform slice queries over a wide row structure.

 `findKeys()` and `findValues()` methods are mere aliases to `find()` methods, thus their performance are identical.

 To tune your slice query, you can define the:

* **starting bound**: the column name from which the results are fetched
* **ending bound**: the column name to which  the results are fetched
* **BoundingMode**: 
    * INCLUSIVE_BOUNDS
    * EXCLUSIVE_BOUNDS
    * INCLUSIVE_START_BOUND_ONLY
    * INCLUSIVE_END_BOUND_ONLY
* **OrderingMode**:
    * ASCENDING
    * DESCENDING
* **count**: maximum number of **matching columns** to be fetched

In addition to the general search methods, **Achilles** creates some shortcuts to fetch first/last n columns:

* findFirst()
* findtFirst(int n)
* findLast()
* findLast(int n)
...


### Iteration

 If you want to fetch a large number of columns to process, it is rarely a good idea to fetch them all in memory. Instead, you can iterate on the matching columns using **WideMap** iterator structure.

 The basic idea of **WideMap** iterator is to fetch matching columns by batch of **_n_** elements. When the iterator reaches the last element of the batch, a new slice query is issued to fetch another batch of **_n_** elements, starting from this last element, excluding.

  As with search operation, you can tune the *WideMap** iterator with the same parameters, except that the **count** parameter specifies **the size of the batch** and not the maximum number of matching columns to be fetched.

### Deletion

 Removing columns is also easy with the API. You can specify the **starting bound**, **ending bound** and **BoundingMode**. It is not possible to set the

* **OrderingMode**: you don't care whether deletion is done in ascending or descending order anyway
* **count**: in the background, **Achilles** relies on an iterator to find matching columns and remove them

<br/>
## KeyValue

 The **KeyValue** type returned by some methods is just a POJO to hold the key/value pair. Below is its signature:


```java
// Constructors

public KeyValue();

public KeyValue(K key, V value);

public KeyValue(K key, V value, int ttl);

// Getters
public K getKey();

public V getValue();

public int getTtl();
```

<br/>
## KeyValueIterator

 The **KeyValueIterator** is a custom Iterator that returns a **KeyValue** instance upon call to *next()*. This iterator is a fork of the original **ColumnSliceIterator** from Hector source code. Basically, the iterator loads batches of _count_ elements in memory and return then upon call to `next()`. When the last element in memory is returned, the iterator will fetch another batch of _count_ elements from **Cassandra** and so on until the last element.
 
 The **KeyValueIterator** also offers the `nextValue()`, `nextKey()` or `nextTtl()` methods to retrieve respectively the value, key or ttl value of each element. This is only a shorthand because in the background **Achilles** does load the whole column in memory.

Behind the scene, **Achilles** relies on Composite slice range queries to do the job.

 **KeyValueIterator** signature:
 
```java
public K nextKey();

public V nextValue();

public Integer nextTtl();
```

<br/>
## Usage 

 Let's check the example with an **User** entity

```java
@Entity 
public class User implements Serializable
{
	private static final long serialVersionUID = 1L;

	@Id
	private Long id;

	@Column
	private String firstname;

	@Column
	private String lastname; 
		
	@Column(table="user_tweets")
	WideMap<UUID,String> userTweets;
}		
```

 The **WideMap** interface is parameterized by a key(UUID) and value(String).
 
 In the above example, the _userTweets_ field is defined as a **WideMap**. It is merely a proxy that lets you interact with the exposed API. To use a **WideMap** you must first retrieve a *managed* entity (either with `em.find()` or `em.merge()`) then invoke the getter on the **WideMap** field:
 
```java
User user = em.find(User.class,1L);
	
//Get handle on the WideMap proxy
WideMap<UUID,String> userTweets = user.getUserTweets();
```
	
 Then you can use any of the methods exposed by the API to insert, search by range or remove tweets. Under the hood **Achilles** relies on slice queries to fetch or insert data into **Cassandra** 
 
```java
// Find the last 5 tweets
List<KeyValue<UUID,String>> recentTweets = userTweets.findLast(5);
```
<br/> 
## Dirty check, laziness and flushing  
 
 Unlike normal fields, **WideMap** fields are not subjects to dirty check by **Achilless**. Similarly, those fields are lazy by nature since they act only as a proxy perform slice queries.
 
> Except during batch mode (see **[Batch Mode]** for more details), any operation on a **WideMap** translates to a direct access to **Cassandra**. A call on `insert()` will persist effectively and immediatly the value into **Cassandra**. There is no need to call `em.merge()`. 

In the same manner, all the `find()` methods fetch the data directly from **Cassandra**, there is nothing such as first level caching done by the **EntityManager**

<br/>
## Performance considerations
	
 For massive insertions, to reduce the number of calls to **Cassandra**, you can use the Batch Mode, check **[Batch Mode]** for more details.
 
 On remove range operations, **Achilles** first fetch data in memory with a slice query before removing them in a batch. This is an inherent limitation of **Cassandra** which cannot perform _remove_slice_ operations (https://issues.apache.org/jira/browse/CASSANDRA-494)
 
 Consequently, giving a too wide range for deletion will deplete quickly your memory. For wide range deletion, use iterator and batch mode to flush deletions by batch.
 
[Batch Mode]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode