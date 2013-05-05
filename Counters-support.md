## The API

To support **Cassandra** distributed counters, **Achilles** introduces the **Counter** type with the following API:

```java
	public Long get();

	public Long get(ConsistencyLevel readLevel);

	public void incr();

	public void incr(ConsistencyLevel writeLevel);

	public void incr(Long increment);

	public void incr(Long increment, ConsistencyLevel writeLevel);

	public void decr();

	public void decr(ConsistencyLevel writeLevel);

	public void decr(Long decrement);

	public void decr(Long decrement, ConsistencyLevel writeLevel);
```

 Like the **WideMap** type, the **Counter** type is a proxy object. Consequently:

 * a **Counter** type can only be created from a _managed_ entity
 * it is not sensible to invoke setter on a **Counter** field

Example:
```java
// Bean mapping
@Entity
public class UserEntity implements Serializable {

	...

	@Column
	private Counter tweetsCount;

	...
}

//Usage
...
UserEntity user = em.find(UserEntity.class,10L);

Counter tweetsCount = user.getTweetCounts();

// Increment the tweet counter
tweetsCount.incr();

// Get the current count for user tweets
Long currentTweetsCount = tweetsCount.get();
...
```
It is possible to have a **Counter WideMap** structure, whose **WideMap** value is of **Counter** type:

```java
// Bean Mapping
@Entity
@WideRow
@Table(name="tweet_counters")
public class TweetCountersEntity implements Serializable {

	@Id
	private Long id;

	@Column
	private WideMap<String,Counter> counters;

	...
}

//Usage
TweetCountersEntity tweetCounters = em.find(TweetCountersEntity.class,10L);

WideMap<String,Counter> counters = tweetCounters.getCounters();

// Increment the tweet count for the timeline
counters.get("TIMELINE").incr();

// Get the tweet count for the user tweet
Long userTweetsCount = counters.get("USERLINE").get();
...
```
<br/>
## Implementation details

 There are two types of Counter proxy supported by **Achilles** : simple counter and counter widemap.

### Simple counters mapping

For simple counters, **Achilles** creates an unique counter column family named _achillesCounterCF_ to store them whatever the entity they belong to. The structure of this column family is:

 1. Key validation class of type **Composite(UTF8Type,UTF8Type)**
 2. Comparator of type **Composite(UTF8Type)** 
 3. Validation class of type **CounterType** 


The partition key is of **Composite** type and has 2 components:

* the first component is the fully qualified class name (FQCN) of the entity
* the second component is the primary key of the entity, serialized with **Jackson** mapper to **String** type 


The column comparator has only one String component and stores the "**field name**" of the counter field in the entity.

 The validation class is of course the native **CounterType**

Example is better than words, let's consider the following mapping:

```java
package com.achilles.entity;

public class StockEntity implements Serializable {

	@Id
	private Long itemId;

	@Column
	private Counter stockCount;

	...
}

public class RatingEntity implements Serializable {

	@Id
	private Long itempId;
 
	@Column
	private Counter likesCount;

	...
}

// Increment the stock for itemId 10 of 5 units

StockEntity stock = em.find(StockEntity.class,10L);
stock.getStockCount().incr(5L);

// Add a new like on this item
RatingEntity rating = em.find(RatingEntity.class,10L);
rating.getLikesCount().incr();

```

 The above examples introduces 2 entities, one representing the stock state for an item and the other representing the popularity of this item.

 Assuming that the initial value is 0 for both counters, below is the representation of the _stockCount_ and _likesCount_ counters in **Cassandra** storage engine:

<table border="1">
	<thead>
		<tr>
			<th>Partition key (row key)</th>
			<th>Colum name/Value</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>"com.achilles.entity.StockEntity:10"</td>
			<td align="center">"stockCount"/5</td>
		</tr>
		<tr>		
			<td>"com.achilles.entity.RatingEntity:10"</td>
			<td align="center">"likesCount"/1</td>
		</tr>
	</tbody>
</table>
 
### Counter WideMap mapping

 For each field of type **Counter WideMap**, **Achilles** creates a dedicated counter column family to store the counter values. The column family structure for a **WideMap\<K,Counter\>** field in an entity of primary key type **ID** is:

 
 1. Key validation class of type **ID**
 2. Comparator of type **Composite(K)** 
 3. Validation class of type **CounterType** 

Example:

```java
// Bean Mapping
@Entity
@WideRow
@Table(name="tweet_counters")
public class TweetCountersEntity implements Serializable {

	@Id
	private Long id;

	@Column
	private WideMap<String,Counter> counters;

	...
}

// Usage
TweetCountersEntity  entity = em.find(TweetCountersEntity.class,152L);
 
WideMap<String,Counter> counters = entity.getCounters();

// Increment the tweet count for the timeline of 2 units
counters.get("TIMELINE").incr(2L);

// Increment the tweet count for the user tweet of 2 units
counters.get("USERLINE").incr(2L);

```
 
 Assuming that the initial value is 0 for both counters, below is the representation of the _counters_ and wide map in **Cassandra** storage engine:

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
			<td align="center">"TIMELINE"/2</td>
			<td align="center">"USERLINE"/2</td>
		</tr>
	</tbody>
</table>

<br/>
 To insert a new counter entry into the wide map, since you cannot create a counter object from scratch, **Achilles** provides the **`info.archinnov.achilles.wrapper.CounterBuilder`** class for the job. This class exposes the same methods as the **Counter** interface.

```java
WideMap<String,Counter> counters = entity.getCounters();

// Insert a new counter column using the CounterBuilder
counters.insert("TAG_LINE",CounterBuilder.incr(5L));

// Insert a new counter column with runtime consistency level
counters.insert("TAG_LINE",CounterBuilder.incr(5L,ConsistencyLevel.QUORUM));
```
<br/>

> It is not possible to insert a counter column with a TTL on a **WideMap** proxy. The method `insert(K key, Counter counter, int ttl)` throws an **UnsupportedOperationException**

> It is not possible to remove a counter column on a **WideMap** proxy. All `remove()` methods throw an **UnsupportedOperationException**


<br/>
## Immediate flushing

 Since distributed counters have been created to have real time update on counters values across many nodes, there is no sense in delaying the flushing of counter values. With this in mind, all operations on counter type will be flushed immediatly to **Cassandra** by **Achilles**, event in Batch mode.

<br/>
## Technical limitation

 The techincal limitations on **Counter** type are bound to their current implementation in **Cassandra**, namely:

 * it is not possible to set a TTL on a counter value, because counter type has no tombstone
 * it is not possible to set a counter value to an arbitrary value. Only increment and decrement operations are allowed
 * it is not possible to **delete/reset** a counter value. It is possible only to remove the entire counter column. Even doing so, you may get value if you performs a read immediatly after the removal

