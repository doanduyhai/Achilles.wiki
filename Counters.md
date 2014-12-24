## API

To support **Cassandra** distributed counters, **Achilles** introduces the **Counter** type with the following API:

```java
	public Long get();

	public void incr();

	public void incr(Long increment);

	public void decr();

	public void decr(Long decrement);

```

 The **Counter** type is a proxy object. Consequently:

 * a **Counter** type can only be retrieved from a _managed_ entity
 * it is not sensible to invoke setter on a **Counter** field on a _managed_ entity. You'll got an Exception anyway
 * invoking getter on a **Counter** from a _managed_ entity will **never** return null. In the background, **Achilles** hit the database to load the counter value and creates a proxy object no matter the counter value exists or not in **Cassandra**
 * to insert a transient entity with initial counter value, use **[Counter Builder]**  

Example:

```java
// Bean mapping
@Entity
public class UserEntity {

	...

	@Column
	private Counter tweetsCount;

	...
}

//Usage
...
UserEntity user = manager.find(UserEntity.class,10L);

Counter tweetsCount = user.getTweetCounts();

// Increment the tweet counter
tweetsCount.incr();

// Get the current count for user tweets
Long currentTweetsCount = tweetsCount.get();
...

//Create a new user with counter value
UserEntity newUser = new UserEntity(10L);
newUser.setTweetCounts(CounterBuilder.incr(15L));

//Insert it
newUser = manager.insert(newUser);
```

<br/>
## Implementation

 There are two types of Counter proxy supported by **Achilles** : simple counter and clustered counters.

### Simple counters mapping

For simple counters, **Achilles** creates an unique counter table named **achilles_counter_table** to store counter values. The structure of this table is:
<pre>
CREATE TABLE achilles_counter_table (
	fqcn text,
	primary key text,
	property_name text,
	counter_value counter,
	PRIMARY KEY ((fqcn,primary_key),property_name)
)
</pre>

The compound primary key has 3 components:

* the first component is the fully qualified class name (FQCN) of the entity
* the second component is the primary key of the entity, serialized with **Jackson** mapper to **String** type 
* the third component is the property name of the counter field in the entity. Thus for a same entity instance, **Achilles** can store many distinct counters
* the partition key is a composite with the **fqcn** and entity **primary key** serialized in **JSON**


##### Example

Example is better than words, let's consider the following mapping:

```java
package com.achilles.entity;

public class StockEntity {

	@PartitionKey
	private Long itemId;

	@Column
	private Counter stockCount;

	...
}

public class RatingEntity {

	@PartitionKey
	private Long itemId;
 
	@Column
	private Counter likesCount;

	...
}

// Increment the stock for itemId 10 of 5 units
StockEntity stock = manager.find(StockEntity.class,10L);
stock.getStockCount().incr(5L);

// Add a new like on this item
RatingEntity rating = manager.find(RatingEntity.class,23L);
rating.getLikesCount().incr();

```

 The above examples introduces 2 entities, one representing the stock state for an item and the other representing the popularity of this item.

 Assuming that the initial value is 0 for both counters, below is the representation of the _stockCount_ and _likesCount_ counters in **Cassandra** storage engine:

<br/>
<table border="1">
	<thead>
		<tr>
			<th>Partition key (row key)</th>
			<th>Colum name/Value</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>"com.achilles.entity.StockEntity":"10"</td>
			<td align="center">"stockCount"/5</td>
		</tr>
		<tr>		
			<td>"com.achilles.entity.RatingEntity":"23"</td>
			<td align="center">"likesCount"/1</td>
		</tr>
	</tbody>
</table>
 
> **Please notice that the primary keys are serialized to JSON. Indeed since primary key values for entities can be of any type, serializing them to JSON to a common _text_ type allow storing counters of different entities in the same table** 
 
### Clustered Counter mapping

 For clustered counters **Achilles** creates a dedicated counter column family to store the counter values.
 A clustered counter entity is defined as an entity

 1. Having an **`@CompoundPrimaryKey`**
 2. Having only **`@Column`** of **Counter** type

Example:

```java
// Bean Mapping
@Entity
@Table(name="tweet_counters")
public class TweetCountersEntity {

	@CompoundPrimaryKey
	private CounterKey id;

	@Column
	private Counter value;

	...

	public static class CounterKey
	{
		@PartitionKey
		private Long userId;

		@ClusteringColumn
		private String counterType;
	}
}

// Usage
TweetCountersEntity  timelineCounter = manager.find(TweetCountersEntity.class,new CounterKey(10L,"TIMELINE"));
TweetCountersEntity  userlineCounter = manager.find(TweetCountersEntity.class,new CounterKey(10L,"USERLINE"));
 

// Increment the tweet count for the timeline of 2 units
timelineCounter.getValue().incr(13L);

// Increment the tweet count for the user tweet of 2 units
userlineCounter.getValue().incr(2L);

```
 
 Assuming that the initial value is 0 for both counters, below is the representation of the clustered counters in **Cassandra** storage engine:

<table border="1">
	<thead>
		<tr>
			<th>Partition key (row key)</th>
			<th>Colum name/Value</th>
			<th>Colum name/Value</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>10</td>
			<td align="center">"TIMELINE"/13</td>
			<td align="center">"USERLINE"/2</td>
		</tr>
	</tbody>
</table>

<br/>


<br/>
## Lazy loading and delayed flushing

 Counter proxies are lazily loaded by **Achilles**, meaning that they are created upon invocation of getter method.

 If no counter value is found in **Cassandra**, **Achilles** still creates a proxy with **null** as _initialCounterValue_.

 At runtime, any invocation of `incr()`, `decr()`, `incr(long increment)` or `decr(long decrement)` will modify the internal state of the proxy. The proxy keeps track of the **delta** resulting from all the increment/decrement operations. 

 At runtime, the first invocation of `get()` will load the distributed counter value from **Cassandra** and stores it as _initialCounterValue_ in the proxy. For any subsequent call on `get()`, **Achilles** will return the _initialCounterValue_ + **delta**.

 At flush time (call `endBatch()`), only the **delta** value will be used to update the distributed counter



<br/>
## Static counters

 It is possible to define static counter columns on a **clustered counter table**

```java

// Bean Mapping
@Entity
@Table(name="tweet_counters")
public class TweetCountersEntity {

  @CompoundPrimaryKey
  private CounterKey id;

  // STATIC COUNTER
  @Column(staticColumn = true)
  private Counter version;

	@Column
	private Counter value;

	...

	public static class CounterKey
	{
		@PartitionKey
		private Long userId;

		@ClusteringColumn
		private String counterType;
	}
} 
``` 

> Please note that it is not possible to define a clustered counter table with only static counters and no non-static counters.

 This limitation is bound to the fact that all increment/decrement on counters are done using `UPDATE` statements and it is forbidden issue updates on static columns with clustering columns.
 
```sql

UPDATE tweet_counters SET version = version + 1 WHERE userid=10 AND counterType='COUNT';  // ERROR

UPDATE tweet_counters SET version = version + 1 WHERE userid=10;  // CORRECT
 
``` 
 
<br/>
## Technical limitation

 The technical limitations on **Counter** type are bound to their current implementation in **Cassandra**, namely:

 * it is not possible to set a **[TTL]** on a counter value
 * it is not possible to set a counter value to an arbitrary value. Only increment and decrement operations are allowed
 * it is not possible to **delete/reset** a counter value. However, it is possible to delete the entire counter column, though it is not really recommended. While removing a counter column, you may get non null value if you performs a read immediately after the removal

[Batch mode]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode#batch-mutations
[TTL]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-ttl-on-an-entity
[Counter Builder]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#counterbuilder
