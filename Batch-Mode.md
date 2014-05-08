## Batch Mutations

Sometimes it is more convenient to stack up all modifications and send them in one request to **Cassandra**. This is called batch mutations. 


 To support batching feature, **Achilles** provides a **BatchingPersistenceManager**. This entity manager exposes the same methods than the normal `PersistenceManager` plus 4 new operations related to batch:

```java

public void startBatch();

public void startBatch(ConsistencyLevel consistencyLevel);

public void endBatch();

public void cleanBatch();
```

* `startBatch()`: start a new batch session with **default application-wide Consistency level**
* `startBatch(ConsistencyLevel consistencyLevel)`: start a new batch session with custom consistency read/write level
* `endBatch()`: end an existing batch session and flush the pending mutation to **Cassandra**
* `cleanBatch()`: clean all pending mutations for the current batch session and reset the state

<br/>
## Implementation details

 The batch session is managed by a _batch flushing context_ in **Achilles**. Unlike an _immediate flushing context_, the latter stacks up modifications and only flush them to **Cassandra** when `endBatch()` is invoked using **atomic batch** feature of **Cassandra 2.0**.

 Insert and update operations are saved in a temporary map inside the _batch flushing context_. 

- The **BatchingPersistenceManager** is stateful and not thread-safe by design because of the _batch flushing context_. 
- A **BatchingPersistenceManager** instance can be obtained by invoking `createBatchingPersistenceManager()` on the **PersistenceManagerFactory** 
- Any **BatchingPersistenceManager** instance should be discarded right after the end of the batch.
- Any _managed_ entity and **Counter** proxy created by a **BatchingPersistenceManager** is bound to the _batch flushing context_ and should be discarded at the end of the batch
- The runtime Consistency level declared when starting a new batch will be applied to any statement inside the batch


> To guarantee sequential **batch statements ordering**, **Achilles** can generates timestamp with micro-second resolution at runtime for each statement in the batch if the configuration property **achilles.batch.force.statements.ordering** is set to **`true`**. **Cassandra 2.0** does not guarantee natively batch ordering with **atomic batch**. Consequently if you want strict ordering of your batch statements it is strongly recommended to synchronize time between different clients using **Achilles**. For more technical details, check [CASSANDRA-6426](https://issues.apache.org/jira/browse/CASSANDRA-6426) and [JAVA-238](https://datastax-oss.atlassian.net/browse/JAVA-238)

<br/>
## Usage 

Let's consider the following **UserEntity**:

```java
@Entity 
public class UserEntity 
{
	@Id
	private Long id;

	@Column
	private String firstname;

	@Column
	private String lastname; 

	@Column
	private Counter tweetsCount; 

	public UserEntity(Long userId,String firstname,String lastname, Counter tweetsCount)
	{...}
}
```

 When the user create a new tweet message, we need to spread the tweet to all its followers. 

```java
// Start batch
BatchingPersistenceManager batchManager = pmf.createBatchingPersistenceManager();
batchManager.startBatch();

UserEntity user = batchManager.find(UserEntity.class,10L);

user.setFirstname("new firstname");
user.setLastname("new lastname");

// Save name change. No flushing yet
batchManager.merge(user);

// Create new user. No flushing yet
batchManager.persist(new UserEntity(10L,"John","DOO",CounterBuilder.incr(10));


// Counter value increment, immediately flushed even if in Batch mode
user.getTweetsCount().incr(2L);

// Flush first user name change and new user creation to Cassandra
batchManager.endBatch();
```

 The above example illustrates how batching mode works. All dirty checking and state changes on the user entity is not flushed when `manager.merge()` is called. Similarly new entities insertion is not flushed until `endBatch()` is called

  However, the counter value increment is flushed immediately to **Cassandra** as per design of counter in **Achilles**

<br/>
## Exception and recovery

 As already mentioned, the **BatchingPersistenceManager** is  stateful so if any exception occurs at flush time, **Achilles** will try to recover by clearing the statement list and cleaning up the _batch flushing context_. Theoretically you can re-use the same instance of **BatchingPersistenceManager** after the exception is caught.

 However it is strongly recommended to create a new **BatchingPersistenceManager** instance and not re-use the previous one because creating a new instance is a very cheap operation.

 All _managed_ entities created by the old **BatchingPersistenceManager** instance should also be discarded because they keep a reference on the (potentially) staled _batch flushing context_.

<br/>
## Batch consistency level

 It is possible to start a batch session with custom consistency levels:

```java
// Spawn new batchManager instance
BatchingPersistenceManager batchManager = persistenceManagerFactory.createBatchingPersistenceManager();

// Start batch with consistency level QUORUM
batchManager.startBatch(ConsistencyLevel.QUORUM);

```

 In the above example, all operation will be done with consistency **QUORUM**.

 If a batch session is started with custom consistency levels:

 * Invoking common operations like `persist()`, `update()` ... with custom consistency levels on the batchManager instance will raise an **AchillesException**
 * Invoking **Counter** operations with custom consistency levels on proxies created by the batchManager instance is allowed though and will override the consistency level defined by the batch


<br/>
## Atomicity

All batch operations are atomic, in the sense that either all upsert statements succeed or they fail. There is no risk having upsert statements partially failed leaving the database in an inconsistent state.

## Statements Ordering

Currently, **statements ordering is not supported by CQL3 batches** (see **[CASSANDRA-6426]** for more details). If you issue several updates on the same column with different values, **Cassandra** will use the following algorithm to solve conflict:

1) if timestamps are different, pick the column with the largest timestamp (the value being a regular column or a tombstone)

2) if timestamps are the same, and one of the columns is a tombstone ('null') - pick the tombstone

3) if timestamps are the same, and none of the columns are tombstones, pick the column with the largest value
 
As you can see, the behavior is quite unexpected. Therefore to support statements ordering **Achilles** can assign a runtime-generated timestamp to each of your batch statement. The timestamp has a micro-second resolution.

**The downside with this approach is that it is required to synchronize the timestamp of all you clients if they access the same set of data. Otherwise you'll risk update interleaving between different cliens having time drift.**

By default, **Achilles** does not generate update statements with runtime generated timestamp with micro-second precision so your statements will use the default **Cassandra** resolution algorithm above. To enable statement ordering please set the config parameter **`achilles.batch.force.statements.ordering`** to **`true`**

[CASSANDRA-6426]: https://issues.apache.org/jira/browse/CASSANDRA-6426
