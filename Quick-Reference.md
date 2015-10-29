Let's consider the following entity for all the below examples:

```java
	
	@Entity
	public class User
	{
		@PartitionKey
		private Long userId;
	
		@Column
		private String firstname;
	
		@Column
		private String lastname;
		
		public User(){}
	
		public User(Long userId, String firstname, String lastname){...}
	
		//Getters & Setters
	}
```

<br/>
## Inserting a transient entity

```java
	
	manager
		.crud()
		.insert(new User(10L,"John","DOE"))
		.execute();
		
```

<br/>
## Updating a property for an entity

```java
	
	manager
		.dsl()
		.update()
		.fromBaseTable()
		.firstName_Set("Jonathan")
		.where()
		.userId_Eq(10L)
		.execute();

```
 
<br/>
## Deleting an entity
### Deleting an entity instance

```java
	
	User user = new User(10L, null, null);
	manager
		.crud()
		.delete(user)
		.execute();
		
```

### Deleting an entity by its id

```java
	
	manager
		.crud()
		.deleteById(10L)
		.execute();
		
```

### Deleting a whole partition

```java
	
	manager
		.crud()
		.deleteByPartitionKeys(10L)
		.execute();
		
```

<br/>
## Deleting a property for an entity
### Using the delete DSL

```java

    manager
    	.dsl()
    	.delete()
    	.biography()
    	.fromBaseTable()
    	.where()
    	.userId_Eq(10L)
    	.execute();
    
```

<br/>
### Using the update DSL
```java
	
	manager
		.dsl()
		.update()
		.fromBaseTable()
		.biography_Set(null)
		.where()
		.userId_Eq(10L)
		.execute();
```

> Do not forget that in **CQL semantics** setting a column to **null** means deleting it

<br/>

## Finding entities with clustering columns 

 For all examples in this section, let's consider the following clustered entity representing a tweet line

```java

	@Entity(table = "lines")
	public class TweetLine
	{
	
		@PartitionKey
		@Column("user_id")
		private Long userId;

		@ClusteringColumn(1)
		@Enumerated
		private LineType type;

		@ClusteringColumn(value = 2, asc = false) // Sort by descending order
		@TimeUUID //Time uuid type in Cassandra
		@Column("tweet_id")
		private UUID tweetId;
		
		@Column
		private String content;
	
		//Getters & Setters
			
		public static enum LineType
		{ USERLINE, TIMELINE, FAVORITELINE, MENTIONLINE}
	}
```

### Find by partition key and clustering columns

 Get the last 10 tweets from timeline, starting from tweet with lastUUID

```java

	// Generate SELECT * FROM lines WHERE user_id = ? AND (type, tweet_id) < (?,?) AND type >= ?  
	List<TweetLine> tweets = manager
		.dsl()
		.select()
		.allColumns_FromBaseTable()
		.where()
		.userId_Eq(10L)
		.type_And_tweetId_Lt(LineType.TIMELINE, lastUUID)
		.type_Gte(LineType.TIMELINE)
		.limit(10)
		.getList();
```

### Iterating through a large set of entities

 Fetch all timeline tweets by batch of 100 tweets
 
```java
	
	Iterator<TweetLine> iterator = manager
		.dsl()
		.select()
		.allColumns_FromBaseTable()
		.where()
		.userId_Eq(10L)
		.type_And_tweetId_Lt(LineType.TIMELINE, lastUUID)
		.type_Gte(LineType.TIMELINE)
		.withFetchSize(100) // Fetch Size = 100 for each page
		.iterator();
	
	while(iterator.hasNext())
	{
		TweetLine timelineTweet = iterator.next();
		...
	}		
```

### Deleting entities with clustering columns  

#### Deleting all timeline tweets

```java
	
	// Generate DELETE * FROM lines WHERE user_id = ? AND tpe = ?
	manager.
		.dsl()
		.delete()
		.allColumns_FromBaseTable()
		.where()
		.userId_Eq(10L)
		.type_Eq(LineType.TIMELINE)
		.execute();
		
```

#### Deleting the whole partition using the **[CRUD API]**

```java
	
	// Generate DELETE * FROM lines WHERE user_id = ?
	manager.
		.crud()
		.deleteByPartitionKeys(10L)
		.execute();
		
```

<br/>
## Mapping UDT

To declare a JavaBean as UDT

```java
	
	@UDT(keyspace = "...", name = "user_udt")
	public class UserUDT
	{
		@Column
		private Long userId;
	
		@Column
		private String firstname;
	
		@Column
		private String lastname;
	
		//Getters & Setters
	}
	
```

 Then you can re-use the UDT in another entity
 
```java
	
	@Entity
	public class Tweet
	{
		@PartitionKey
		@TimeUUID
		private UUID id
	
		@Column
		private String content;
	
		@Column
		@Frozen
		private UserUDT author;
	
		//Getters & Setters
	}	
```

> Please notice that the **`@Frozen`** annotation is mandatory for UDT

<br/>
## Accessing Meta Classes for Encoding/Decoding functions

**Achilles** annotation processor will generate, for each entity:

1. An **`EntityClassName_Manager`** class
2. An **`EntityClassName_AchillesMeta`** class

The **`EntityClassName_AchillesMeta`** class provides the following methods for encoding/decoding:

1. `public T createEntityFrom(Row row)`: self-explanatory
2. `public ConsistencyLevel readConsistency(Optional<ConsistencyLevel> runtimeConsistency)`: retrieve read consistency from
runtime value, static configuration and default consistency configuration in **Achilles**
3. `public ConsistencyLevel writeConsistency(Optional<ConsistencyLevel> runtimeConsistency)`: retrieve write consistency from
runtime value, static configuration and default consistency configuration in **Achilles**
4. `public ConsistencyLevel serialConsistency(Optional<ConsistencyLevel> runtimeConsistency)`: retrieve serial consistency from
runtime value, static configuration and default consistency configuration in **Achilles**
5. `public InsertStrategy insertStrategy()`: determine insert strategy using static annotation and **Achilles** global
configuration
6. `public void triggerInterceptorsForEvent(Event event, T instance)` : trigger all registered interceptors for this entity 
type on the provided instance, given the event type

Each meta class contains a `public static` field for each property. For example, given the following entity:

```java

	@Entity
	public static User {
	
		@PartitionKey
		private Long userId;
	
		@Column
		private String firstname;
	
		@Column
		private String lastname;
		
		@Column
		private Set<String> favoriteTags;
		 
		... 
	}

```

The **`User_AchillesMeta`** class will expose the following **static property metas**:

1. `User_AchillesMeta.userId` 
2. `User_AchillesMeta.firstname` 
3. `User_AchillesMeta.lastname` 
4. `User_AchillesMeta.favoriteTags` 
    
Each property meta class will expose:
    
1. `public VALUETO encodeFromJava(VALUEFROM javaValue)`: encode the given Java value into CQL-compatible value using the **[Codec System]**
2. `public VALUEFROM decodeFromGettable(GettableData gettableData)`: decode the value of the current property from the **`GettableData`** object.
The **`GettableData`** is the common interface for `com.datastax.driver.core.Row`, `com.datastax.driver.core.UDTValue` 
and `com.datastax.driver.core.TupleValue`
      
<br/>
## Querying Cassandra
### Native query using the **[Query API]**

```java

	final Statement statement = session.newSimpleStatement("SELECT firstname,lastname FROM user LIMIT :lim");
	List<TypedMap> rows = userManager
		.query()
		.nativeQuery(statement, 100)
		.getList();
	
	for(TypedMap row : rows)
	{
		String firstname = row.getTyped("firstname");
		String lastname = row.getTyped("lastname");
		...
	}
	
```


### Typed query using the **[Query API]**

```java
	
	final Statement statement = session.newSimpleStatement("SELECT firstname,lastname FROM user LIMIT :lim");

	List<User> users = userManager
		.query()
		.typedQueryForSelect(statement, 100)
		.getList();
	
	for(User user : user)
	{
		...
	}
	
```
 


<br/>
## Asynchronous execution
### Asynchronous for the **[CRUD API]**

```java
	
	final CompletableFuture<Empty> futureInsert = userManager
		.crud()
		.insert(new User(...))
		.executeAsync();
		
	
	final CompletableFuture<User> futureUser = userManager
		.crud()
		.findById(10L)
		.executeAsync();	
    			
    			
	final CompletableFuture<Empty> futureDelete = userManager
		.crud()
		.deleteById(10L)
		.executeAsync();
    	
```
>Note: **Empty** is a singleton enum to avoid returning a CompletableFuture of **null**

### Asynchronous for the **[DSL API]**

```java
	
	final CompletableFuture<List<TweetLine>> futureTweets = tweetManager
		.dsl()
		.select()
		.allColumns_FromBaseTable()
		.where()
		.userId_Eq(10L)
		.type_Eq(LineType.TIMELINE)
		.limit(30)
		.getListAsync();
		
	
	final CompletableFuture<Empty> futureUpdate = userManager
		.dsl()
		.update()
		.fromBaseTable()
		.lastname_Set("new lastname")
		.where()
		.userId_Eq(10L)
		.executeAsync();	
    			
    			
	final CompletableFuture<Empty> futureDelete = tweetManager
		.dsl()
		.delete()
		.allColumns_FromBaseTable()
		.where()
		.userId_Eq(10L)
		.type_Eq(LineType.TIMELINE)
		.executeAsync();
    	
```

### Asynchronous for the **[Query API]**

```java

	final Statement statement = session.newSimpleStatement("SELECT firstname,lastname FROM user LIMIT :lim");
	CompletableFuture<List<TypedMap>> futureTypedMaps = userManager
		.query()
		.nativeQuery(statement, 100)
		.getListAsync();
	
	CompletableFuture<List<User>> futureUsers = userManager
		.query()
		.typedQueryForSelect(statement, 100)
		.getListAsync();
	
```

<br/>
## Getting the ExecutionInfo back
### For the **[CRUD API]**

```java
	
	final ExecutionInfo executionInfo = userManager
		.crud()
		.insert(new User(...))
		.executeWithStats();
	
	final ExecutionInfo executionInfo = userManager
		.crud()
		.deleteById(10L)
		.executeWithStats();
		
	
	final Tuple2<User, ExecutionInfo> resultWithExecInfo = userManager
		.crud()
		.findById(10L)
		.getWithStats();
			
```		

### For the **[DSL API]**

```java
	
	final Tuple2<List<TweetLine>, ExecutionInfo> tweetsWithStats = tweetManager
		.dsl()
		.select()
		.allColumns_FromBaseTable()
		.where()
		.userId_Eq(10L)
		.type_Eq(LineType.TIMELINE)
		.limit(30)
		.getListWithStats();
		
	
	final ExecutionInfo executionInfo = userManager
		.dsl()
		.update()
		.fromBaseTable()
		.lastname_Set("new lastname")
		.where()
		.userId_Eq(10L)
		.executeWithStats();	
    			
    			
	final ExecutionInfo executionInfo = tweetManager
		.dsl()
		.delete()
		.allColumns_FromBaseTable()
		.where()
		.userId_Eq(10L)
		.type_Eq(LineType.TIMELINE)
		.executeWithStats();
    	
```

### For the **[Query API]**

```java

	final Statement statement = session.newSimpleStatement("SELECT firstname,lastname FROM user LIMIT :lim");
	Tuple2<List<TypedMap>, ExecutionInfo> typedMapsWithStats = userManager
		.query()
		.nativeQuery(statement, 100)
		.getListWithStats();
	
	Tuple2<List<User>, ExecutionInfo> usersWithStats = userManager
		.query()
		.typedQueryForSelect(statement, 100)
		.getListWithStats();
	
```

<br/>
## Working with consistency level
### Defining consistency statically

```java
	
	@Entity
	@Consistency(read=ConsistencyLevel.ONE, write=ConsistencyLevel.QUORUM, serial = ConsistencyLevel.SERIAL)
	public class User
	{
		...
	}
```
### Setting consistency level at runtime

```java
	  
	userManager
		.crud()
	   	...
	   	.withConsistencyLevel(ConsistencyLevel.QUORUM)
	   	...
	
	userManager
		.dsl()
	   	...
	   	.withConsistencyLevel(ConsistencyLevel.QUORUM)
	   	...	      	
		
```

<br/>
## Working with TTL
### Defining TTL statically
```java
	  
	@Entity
	@TTL(1000)
	public class User
	{
		...
	}
	
```

### Setting TTL at runtime

```java

	userManager
		.crud()
		.insert(...)
		...
		.usingTimeToLive(10)
		...
		
	userManager
		.dsl()
		.update()
		...
		.usingTimeToLive(10)
		...
```

<br/>
## Working with Timestamp

```java

	userManager
		.crud()
		.insert(...)
		...
		.usingTimestamp(new Date().getTime())
		...

	userManager
		.crud()
		.deleteById(...)
		...
		.usingTimestamp(new Date().getTime())
		...
				
	userManager
		.dsl()
		.update()
		...
		.usingTimestamp(new Date().getTime())
		...
		
	userManager
		.dsl()
		.delete()
		...
		.usingTimestamp(new Date().getTime())
		...	
				
```


<br/>
## Working with Lightweight Transaction
### API

```java

	userManager
		.crud()
		.insert(...)
		...
		.ifNotExists()
		...

	userManager
		.crud()
		.deleteById(...)
		...
		.ifExists()
		...

	userManager
		.dsl()
		.update()
		...
		.ifExists()
		...		

	userManager
		.dsl()
		.update()
		.fromBaseTable()
		.firstName_Set("new firstname")
		...
		.ifFirstname_Eq("previous_firstname")
		...		

	userManager
		.dsl()
		.delete()
		...
		.ifExists()
		...		

	userManager
		.dsl()
		.delete()
		...
		.ifFirstname_Eq("previous_firstname")
		...		
		
```

### LWT Result Listener

To have tighter control on LWT updates, inserts or deletes, **Achilles** lets you inject a listener for LWT operations result. 

```java

	LWTResultListener lwtListener = new LWTResultListener() {
	
		@Override
		public void onSuccess() {
			// Do something on success
			// Default method does NOTHING
		}
	
		@Override
		public void onError(LWTResult lwtResult) {
		
			//Get type of LWT operation that fails
			LWTResult.Operation operation = lwtResult.operation();
			
			// Print out current values
			TypedMap currentValues = lwtResult.currentValues(); 
			for(Entry<String,Object> entry: currentValues.entrySet()) {
				System.out.println(String.format("%s = %s",entry.getKey(), entry.getValue()));			
			}
		}
	};
	
	userManager
		.crud()
		.insert(new User(...))
		.ifNotExists()
		.withLWTResultListener(lwtListener)
		.execute();
	
	//OR
	
	userManager
		.crud()
		.insert(new User(...))
		.ifNotExists()
		.withLWTResultListener(lwtResult -> logger.error("Error : " + lwtResult))
		.execute();
```

<br/>
## Using counter type

```java
	
	@Entity(table = "retweet_count")
	public class Retweets {
	
		@PartitionKey
		@Column("user_id")
		private Long userId;
		
		@ClusteringColumn(1)
		@Enumerated
		private LineType type;

		@ClusteringColumn(value = 2, asc = false)
		@TimeUUID
		@Column("tweet_id")
		private UUID tweetId;
		
		@Counter
		@Column("direct_retweets")		
		private Long directRetweets;
				
		@Counter
		@Column("total_retweets")		
		private Long totlRetweets;		
	
		//Getters & Setters
	}
	
```

Once the entity mapping is defined the **[CRUD API]** for counter tables
is restricted to **`deleteById()`** and  **`deleteByPartitionKeys()`** methods (no **`insert()`**).

<br/>
## Simple object mapping

 You can use the **Manager** object for simple object mapping
```java

	// Execution of custom query
	Row row = session.execute(...).one();
	
	User user = userManager.mapFromRow(row);
	
```

<br/>
## Getting native Session and Cluster object

 You can retrieve the native **Session** and **Cluster** object from the **Manager** 

```java

	
	Session session = userManager.getNativeSession();
	
	Cluster cluster = userManager.getNativeCluster();
	
```

<br/>
## Generating bound statements/query string from the APIs

Generating **`com.datastax.driver.core.BoundStatement`**

```java

	BoundStatement bs = userManager
		.crud()
		...
		.generateAndGetBoundStatement();

	BoundStatement bs = userManager
		.dsl()
		...
		.generateAndGetBoundStatement();
		
```

Generating **query string**

```java

	String statement = userManager
		.crud()
		...
		.getStatementAsString();

	String statement = userManager
		.dsl()
		...
		.getStatementAsString();
		
```

<br/>
## Extract bound values from the APIs

Extract **raw bound values**

```java

	 List<Object> boundValues = userManager
		.crud()
		...
		.getBoundValues();

	List<Object> boundValues = userManager
		.dsl()
		...
		.getBoundValues();
		
```

Extract **encoded** bound values. The encoding relies on **Achilles** **[Codec System]**

```java

	 List<Object> encodedBoundValues = userManager
		.crud()
		...
		.getEncodedBoundValues();

	List<Object> encodedBoundValues = userManager
		.dsl()
		...
		.getEncodedBoundValues();
		
```

<br/>
## Injecting schema name at runtime

Normally you define the keyspace/table name statically using the **`@Entity`** annotation.
However, in a multi-tenant environment, the keyspace/table name is not known ahead of time but only
during runtime. For this, **Achilles** defines an interface **`SchemaNameProvider`**:

```java

	public interface SchemaNameProvider {
	
		/**
		 * Provide keyspace name for entity class
		 */
		<T> String keyspaceFor(Class<T> entityClass);
	
		/**
		 * Provide table name for entity class
		 */
		<T> String tableNameFor(Class<T> entityClass);
	}

```

 You can implement this interface and inject the schema name provider at runtime. Both **[CRUD API]** and
**[DSL API]** accept dynamic binding of schema name:
 
```java
	
	final SchemaNameProvider dynamicProvider = ...;
 	
	userManager
		.crud()
		...
		.withSchemaNameProvider(dynamicProvider)
		.execute();
 		
	userManager
		.dsl()
		.select()
		...
		.from(dynamicProvider)
		.where()
		...
     		
	userManager
		.dsl()
		.update()
		.from(dynamicProvider)
		...
		.where()
		...

	userManager
		.dsl()
		.delete()
		...
		.from(dynamicProvider)
		...
		.where()
		... 
		
```


<br/>
## Generating DDL scripts

### Using DML logs
Sometime it is nice to let **Achilles** generate for you the `CREATE TABLE` script. To do that:

* Set up unit test using **[Achilles JUnit test resource]** 
* Activate the DDL logging by setting **DEBUG** level on the logger `ACHILLES_DDL_SCRIPT` 

```xml
    <logger name="ACHILLES_DDL_SCRIPT">
        <level value="DEBUG" />
    </logger>
```

### Using the **SchemaGenerator**

**Achilles** provides a module **`achilles-schema-generator`** to help you generate
CQL schema scripts for your entities. More details **[here]**

<br/>
## Generating DML statements

To debug **Achilles** behavior, you can enable DML statements logging by setting **DEBUG** level on the logger `ACHILLES_DML_STATEMENT`
 
```xml
    <logger name="ACHILLES_DML_STATEMENT">
        <level value="DEBUG" />
    </logger>
```
 

[CRUD API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#crud
[DSL API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#dsl
[Query API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#query
[Codec System]: https://github.com/doanduyhai/Achilles/wiki/Codec-System
[LWTCondition]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#lwtcondition
[Achilles JUnit test resource]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#test-resources
[Asynchronous Operations]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations
[here]: https://github.com/doanduyhai/Achilles/wiki/Schema-Generator