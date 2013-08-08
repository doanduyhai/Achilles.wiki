## Batch Mutations

Sometimes it is more convenient to pile up all modifications and send them in one request to **Cassandra**. This is called batch mutations. 


 To support batching feature, **Achilles** provides a **CQLBatchingEntityManager** / **ThriftBatchingEntityManager**. This entit manager exposes the same methods than the normal `EntityManager` plus 4 new operations related to batch:

```java

public void startBatch();

public void startBatch(ConsistencyLevel readLevel, ConsistencyLevel writeLevel);

public void endBatch();

public void cleanBatch();
```

* `startBatch()`: start a new batch session
* `startBatch(ConsistencyLevel readLevel, ConsistencyLevel writeLevel)`: start a new batch session with custom consistency levels
* `endBatch()`: end an existing batch session and flush the pending mutation to **Cassandra**
* `cleanBatch()`: clean all pending mutations for the current batch session and reset the state

<br/>
## Implementation details

 The batch session is managed by a _batch flushing context_ in **Achilles**. Unlike an _immediate flushing context_, the latter builds up modifications and only flush them to **Cassandra** when `endBatch()` is invoked.

 Insert and update operations are added to a mutator by **Achilles** and saved in a temporary map inside the _batch flushing context_. 


 For **CQL**, **Achilles** piles up all statements (prepared or simple queries) in a list and execute them using CQL3 native batch mode. Not much to say. For **Thrift** there is one mutator object per column family. At flush time, all the mutator are sent to **Cassandra** and the mutator map is cleared.

- The **BatchingEntityManager** is statefull and not thread-safe by design because of the _batch flushing context_. 
- A **BatchingEntityManager** instance can be obtained by invoking `createBatchingEntityManager()` on the **EntityManagerFactory** 
- Any **BatchingEntityManager** instance should be discarded right after the end of the batch.
- Any _managed_ entity and **Counter** proxies created by a **BatchingEntityManager** is bound to the _batch flushing context_ and should be discarded at the end of the batch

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
CQLBatchingEntityManager batchEm = entityManagerFactory.createBatchingEntityManager();
batchEm.startBatch();

UserEntity user = batchEm.find(UserEntity.class,10L);

user.setFirstname("new firstname");
user.setLastname("new lastname");

// Save name change. No flushing yet
batchEm.merge(user);

// Create new user. No flusing yet
batchEm.persist(new UserEntity(10L,"John","DOO",CounterBuilder.incr(10));


// Counter value increment, immediatly flushed even if in Batch mode
user.getTweetsCount().incr(2L);

// Flush first user name change and new user creation to Cassandra
batchEm.endBatch();
```

 The above example illustrates how batching mode works. All dirty checking and state changes on the user entity is not flushed when `em.merge()` is called. Similarly new entities insertion is not flushed until `endBatch()` is called

  However, the counter value increment is flushed immediatly to **Cassandra** as per design of counter in **Achilles**

<br/>
## Exception and recovery

 As already mentioned, the **BatchingEntityManager** is stateful so if any exception occurs at flush time, **Achilles** will try to recover by clearing the statement list/mutator map and cleaning up the _batch flushing context_. Theorically you can re-use the same instance of **BatchingEntityManager** after the exception is caught.

 However it is strongly recommended to create a new **BatchingEntityManager** instance and not re-use the previous one because creating a new instance is a very cheap operation.

 All _managed_ entities created by the old **BatchingEntityManager** instance should also be discarded because they keep a reference on the (potentially) staled _batch flushing context_.

<br/>
## Batch consistency level

 It is possible to start a batch session with custom consistency levels:

```java
// Spawn net batchEm instance
CQLBatchingEntityManager batchEm = entityManagerFactory.createBatchingEntityManager();

// Start batch with custom consistency levels
batchEm.startBatch(ConsistencyLevel.ONE,ConsistencyLevel.QUORUM);

```

 In the above example, all read operation will be done with consistency **ONE** and write operations with consistency **QUORUM**.

 If a batch session is started with custom consistency levels:

 * Invoking common operations like `persist()`, `merge()` ... with custom consistency levels on the batchEm instance will raise an **AchillesException**
 * Invoking **Counter** operations with custom consistency levels on proxies created by the batchEm instance is allowed though


<br/>
## Atomicity

 For **CQL** version only, all batch operations are atomic, in the sense that either all upsert statements succeed or they fail. There is no risk having upsert statements partially failed leaving the database in an inconsistent state.

 Atomicity is not possible with **Thrift** because not supported at protocol level.