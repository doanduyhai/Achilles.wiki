Table of content

* [Inserting an entity]
* [Inserting an entity as JSON]
* [Updating all non-null fields for an entity]
* [Updating a property for an entity using JSON]
* [Deleting an entity]
    * [Deleting an entity instance]
    * [Deleting an entity by its id]
    * [Deleting a whole partition]
* [Deleting a property for an entity]
    * [Using the delete DSL]
    * [Using the delete DSL with JSON]
    * [Using the update DSL]
* [Finding entities with clustering columns]
    * [Find by partition key and clustering columns]
* [Indexed queries]
    * [Indexed query using native secondary index]
    * [Indexed query using SASI]
    * [Indexed query using DSE Search]
* [Raw queries]
    * [Native query using the RAW API]
    * [Typed query using the RAW API]
* [Iterating through a large set of entities]    
* [Deleting entities with clustering columns]
    * [Deleting all timeline tweets]
    * [Deleting the whole partition using the CRUD API]
* [Mapping UDT]
* [Accessing Meta Classes for Encoding/Decoding functions]
* [Asynchronous execution]
    * [Asynchronous for the CRUD API]
    * [Asynchronous for the DSL API]
    * [Asynchronous for the RAW API]
* [Getting the ExecutionInfo back]
    * [For the CRUD API]
    * [For the DSL API]
    * [For the RAW API]
* [Working with consistency level]
    * [Defining consistency level statically]
    * [Setting consistency level at configuration]
    * [Setting consistency level at runtime]
* [Working with TTL]
    * [Defining TTL statically]
    * [Setting TTL at runtime]
* [Working with Timestamp]
* [Working with Lightweight Transaction]
    * [LWT API]
    * [LWT Result Listener]
* [Using counter type]
* [Using materialized views]
* [Mapping functions]
* [Achilles as a simple object mapper]
    * [Simple object mapping]
    * [Getting native Session and Cluster object]
    * [Generating bound statements/query string from the APIs]
    * [Extract bound values from the APIs]
* [Injecting schema name at runtime]
* [Showing DDL logs]
* [Showing DML statements]
* [Using the SchemaGenerator]

<br/>

Let's consider the following entity for all the below examples:

```java
	
	@Table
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

## Inserting an entity

```java
	
	manager
		.crud()
		.insert(new User(10L,"John","DOE"))
		.execute();
		
```

## Inserting an entity as JSON 

> **feature available only from Cassandra 2.2.x and after**

```java
	
	manager
		.crud()
		.insertJSON("{\"userid\": 10, \"firstname\": \"John\", \"lastname\": \"DOE\"}")
		.execute();
		
```


<br/>

## Updating all non-null fields for an entity

```java
	
	manager
		.crud()
		.update(entity)
		.execute();

```

<br/>
## Updating a property for an entity

```java
	
	manager
		.dsl()
		.update()
		.fromBaseTable()
		.firstName().Set("Jonathan")
		.where()
		.userId().Eq(10L)
		.execute();

```

<br/>

## Updating a property for an entity using JSON

> **feature available only from Cassandra 2.2.x and after**

```java
	
	manager
		.dsl()
		.update()
		.fromBaseTable()
		.firstName().Set_FromJSON("\"Jonathan\"")
		.where()
		.userId().Eq_FromJSON("10")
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
    	.userId().Eq(10L)
    	.execute();
    
```

### Using the delete DSL with JSON

> **feature available only from Cassandra 2.2.x and after**

```java

    manager
    	.dsl()
    	.delete()
    	.biography()
    	.fromBaseTable()
    	.where()
    	.userId().Eq_FromJSON("10")
    	.execute();
```    

<br/>

### Using the update DSL
```java
	
	manager
		.dsl()
		.update()
		.fromBaseTable()
		.biography.Set(null)
		.where()
		.userId().Eq(10L)
		.execute();
```

> Do not forget that in **CQL semantics** setting a column to **null** means deleting it

<br/>

## Finding entities with clustering columns 

 For all examples in this section, let's consider the following clustered entity representing a tweet line

```java

	@Table(table = "lines")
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
		.userId().Eq(10L)
		.type_And_tweetId().type_And_tweetId_Lt_And_type_Gte(LineType.TIMELINE, lastUUID, LineType.TIMELINE) 
		.limit(10)
		.getList();
```

## Indexed queries
### Indexed query using native secondary index

```java

@Table
    public class User {
   
        @PartitionKey
        private UUID user_id;
        
        ...
        
        @Index
        @Column
        private int age;
        
        ... 
    }
    
    manager.
        .indexed()
        .select()
        .allColumns_FromBaseTable()
        .where()
        .indexed_age().Eq(32)
        ....
```

### Indexed query using SASI

```java

@Table
    public class User {
   
        @PartitionKey
        private UUID user_id;
        
        ...

        @SASI(indexMode = IndexMode.CONTAINS, analyzed = true, analyzerClass = Analyzer.NON_TOKENIZING_ANALYZER, normalization = Normalization.LOWERCASE)
        @Column
        private String name;

        @SASI(indexMode = IndexMode.PREFIX, analyzed = false)
        @Column        
        private String country:
                
        @SASI
        @Column
        private int age;
        
        ... 
    }
    
    manager.
        .indexed()
        .select()
        .allColumns_FromBaseTable()
        .where()
        .indexed_name().Contains("John")
        .indexed_age().Gte_And_Lte(25, 35)
        .indexed_country().Eq("USA")
        ....
        
```

### Indexed query using DSE Search

```java

@Table
    public class User {
   
        @PartitionKey
        private UUID user_id;
        
        ...

        @DSE_Search(fullTextSearchEnabled = true)
        @Column
        private String name;

        @DSE_Search
        @Column        
        private String country:
                
        @DSE_Search
        @Column
        private int age;
        
        ... 
    }
    
    //Standard usage
    manager.
        .indexed()
        .select()
        .allColumns_FromBaseTable()
        .where()
        .search_on_name().Contains("John")
        .search_on_age().Gte_And_Lte(25, 35)
        .search_on_country().Eq("USA")
        ....
        
    
    //Raw Predicate    
    manager.
        .indexed()
        .select()
        .allColumns_FromBaseTable()
        .where()
        .search_on_name().RawPredicate("*Jo??y*")
        ....

    //Raw Solr query with OR predicate
    manager.
        .indexed()
        .select()
        .allColumns_FromBaseTable()
        .where()
        .rawSolrQuery("(name:*John* OR login:jdoe*) AND age:[25 TO 35]")
        ....        
        
```


## Raw queries
### Native query using the **[RAW API]**

```java

	final Statement statement = session.newSimpleStatement("SELECT firstname,lastname FROM user LIMIT :lim");
	List<TypedMap> rows = userManager
		.raw()
		.nativeQuery(statement, 100)
		.getList();
	
	for(TypedMap row : rows)
	{
		String firstname = row.getTyped("firstname");
		String lastname = row.getTyped("lastname");
		...
	}
	
```


### Typed query using the **[RAW API]**

```java
	
	final Statement statement = session.newSimpleStatement("SELECT firstname,lastname FROM user LIMIT :lim");

	List<User> users = userManager
		.raw()
		.typedQueryForSelect(statement, 100)
		.getList();
	
	for(User user : user)
	{
		...
	}
	
```

<br/>

## Iterating through a large set of entities

 Fetch all timeline tweets by batch of 100 tweets
 
```java
	
	Iterator<TweetLine> iterator = manager
		.dsl()
		.select()
		.allColumns_FromBaseTable()
		.where()
		.userId().Eq(10L)
		.type_And_tweetId().type_And_tweetId_Lt_And_type_Gte(LineType.TIMELINE, lastUUID, LineType.TIMELINE)
		.withFetchSize(100) // Fetch Size = 100 for each page
		.iterator();
	
	while(iterator.hasNext())
	{
		TweetLine timelineTweet = iterator.next();
		...
	}		
```

## Deleting entities with clustering columns  

### Deleting all timeline tweets

```java
	
	// Generate DELETE * FROM lines WHERE user_id = ? AND tpe = ?
	manager.
		.dsl()
		.delete()
		.allColumns_FromBaseTable()
		.where()
		.userId().Eq(10L)
		.type().Eq(LineType.TIMELINE)
		.execute();
		
```

### Deleting the whole partition using the **[CRUD API]**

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
	
	@Table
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

> Please notice that the **`@Frozen`** annotation is mandatory for UDT. Unfrozen UDT is only available for Cassandra 3.6 and after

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

	@Table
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
		.userId().Eq(10L)
		.type().Eq(LineType.TIMELINE)
		.limit(30)
		.getListAsync();
		
	
	final CompletableFuture<Empty> futureUpdate = userManager
		.dsl()
		.update()
		.fromBaseTable()
		.lastname_Set("new lastname")
		.where()
		.userId().Eq(10L)
		.executeAsync();	
    			
    			
	final CompletableFuture<Empty> futureDelete = tweetManager
		.dsl()
		.delete()
		.allColumns_FromBaseTable()
		.where()
		.userId().Eq(10L)
		.type().Eq(LineType.TIMELINE)
		.executeAsync();
    	
```

### Asynchronous for the **[RAW API]**

```java

	final Statement statement = session.newSimpleStatement("SELECT firstname,lastname FROM user LIMIT :lim");
	CompletableFuture<List<TypedMap>> futureTypedMaps = userManager
		.raw()
		.nativeQuery(statement, 100)
		.getListAsync();
	
	CompletableFuture<List<User>> futureUsers = userManager
		.raw()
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
		.userId().Eq(10L)
		.type().Eq(LineType.TIMELINE)
		.limit(30)
		.getListWithStats();
		
	
	final ExecutionInfo executionInfo = userManager
		.dsl()
		.update()
		.fromBaseTable()
		.lastname_Set("new lastname")
		.where()
		.userId().Eq(10L)
		.executeWithStats();	
    			
    			
	final ExecutionInfo executionInfo = tweetManager
		.dsl()
		.delete()
		.allColumns_FromBaseTable()
		.where()
		.userId().Eq(10L)
		.type().Eq(LineType.TIMELINE)
		.executeWithStats();
    	
```

### For the **[RAW API]**

```java

	final Statement statement = session.newSimpleStatement("SELECT firstname,lastname FROM user LIMIT :lim");
	Tuple2<List<TypedMap>, ExecutionInfo> typedMapsWithStats = userManager
		.raw()
		.nativeQuery(statement, 100)
		.getListWithStats();
	
	Tuple2<List<User>, ExecutionInfo> usersWithStats = userManager
		.raw()
		.typedQueryForSelect(statement, 100)
		.getListWithStats();
	
```

<br/>

## Working with consistency level
### Defining consistency level statically

```java
	
	@Table
	@Consistency(read=ConsistencyLevel.ONE, write=ConsistencyLevel.QUORUM, serial = ConsistencyLevel.SERIAL)
	public class User
	{
		...
	}
```

### Setting consistency level at configuration

```java

    managerFactory
        .builder(cluster)
        .withDefaultWriteConsistency(ConsistencyLevel.LOCAL_QUORUM)
        .withDefaultReadConsistency(ConsistencyLevel.LOCAL_QUORUM)
        .withDefaultSerialConsistency(ConsistencyLevel.LOCAL_SERIAL)
        .withDefaultWriteConsistencyMap(ImmutableMap.of("simple", ConsistencyLevel.LOCAL_ONE,"entity_static_annotations", ConsistencyLevel.TWO))
        ...
```

For more details, see [Consistency settings priority] (https://github.com/doanduyhai/Achilles/wiki/Consistency-Level#settings-priority)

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
	  
	@Table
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
### LWT API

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
		.firstName().Set("new firstname")
		...
		.if_Firstname().Eq("previous_firstname")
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
		.if_Firstname().Eq("previous_firstname")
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
	
	@Table(table = "retweet_count")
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

## Using materialized views

> **feature only available from Cassandra 3.0.X and after**

To declare a materialized view, use the **@MaterializedView** annotation:
 
```java

@MaterializedView(baseEntity = EntitySensor.class, view = "sensor_by_type")
public class ViewSensorByType {

    @PartitionKey
    @Enumerated
    private SensorType type;

    @ClusteringColumn(1)
    private Long sensorId;

    @ClusteringColumn(2)
    private Long date;

    @Column
    private Double value;
    
    ...
    //Getters & setters
}

@Table(table = "sensor")
public class EntitySensor {

    @PartitionKey
    private Long sensorId;

    @ClusteringColumn
    private Long date;

    @Enumerated
    @Column
    private SensorType type;

    @Column
    private Double value;
    
    ...
    //Getters & setters
}                
```

 The view should reference a base table using the attribute **`baseEntity`**.  It should also re-use the same
columns that belong to the base table primary key, possibly in a different order.
 
 **Achilles** will generate only SELECT APIs for those views, UPDATE and DELETE operations are not possible.
 
 See **[Materialized View Mapping]** for more details

<br/>

## Mapping Functions

> **feature only available from Cassandra 2.2.X and after**


You can declare the **signature** of your functions in a class/interface so that **Achilles** can generate type-safe
API for you to be able to invoke them in the Select DSL API.

For this, use the **`@FunctionRegistry`** annotation:

For more details, see **[Functions Mapping]**

```java

@FunctionRegistry
public interface MyFunctionRegistry {

    Long convertToLong(String longValue);
}
```

> Please note that you'll need to declare your user-defined function by yourself with **Cassandra**, **Achilles** only
takes care of the function signature for the code generation, not the function declaration.


<br/>

## Achilles as a simple object mapper
### Simple object mapping

 You can use the **Manager** object for simple object mapping
```java

	// Execution of custom query
	Row row = session.execute(...).one();
	
	User user = userManager.mapFromRow(row);
	
```

<br/>

### Getting native Session and Cluster object

 You can retrieve the native **Session** and **Cluster** object from the **Manager** 

```java

	
	Session session = userManager.getNativeSession();
	
	Cluster cluster = userManager.getNativeCluster();
	
```

<br/>

### Generating bound statements/query string from the APIs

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

### Extract bound values from the APIs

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

Normally you define the keyspace/table name statically using the **`@Table`** annotation.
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
		.withSchemaNameProvider(dynamicProvider)
		...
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

## Showing DDL logs
Sometime it is nice to let **Achilles** generate for you the `CREATE TABLE` script. To do that:

* Set up unit test using **[Achilles JUnit test resource]** 
* Activate the DDL logging by setting **DEBUG** level on the logger `ACHILLES_DDL_SCRIPT` 

```xml
    <logger name="ACHILLES_DDL_SCRIPT">
        <level value="DEBUG" />
    </logger>
```

## Showing DML statements
It is possible to display DML statements at runtime. You can:
 
* either set the logger `ACHILLES_DML_STATEMENT` level to **DEBUG**. It will display DML statements for **all** managed entities
    .Example:
    ```xml
      <logger name="ACHILLES_DML_STATEMENT">
          <level value="DEBUG" />
      </logger>
    ```     
* or set your own entity logger level to **DEBUG**. In this case only DML queries executed against your entity will be displayde 
    .Example:
    ```xml
      <logger name="com.project.test.MyEntity">
          <level value="DEBUG" />
      </logger>
    ```

By default **Achilles** will display the first 10 returned rows in the log if `ACHILLES_DML_STATEMENT` logger or your entity logger is debug-enabled.
To configure the max returned rows, you can either:

* use `ManagerFactoryBuilder.withMaxDMLResultsDisplayed()` when configuring **Achilles**
* use `manager.dsl().select()....withDMLResultsDisplaySize()` at runtime 
* use `manager.raw().typedQueryForSelect()....withDMLResultsDisplaySize()` at runtime 
* use `manager.raw().nativeQuery()....withDMLResultsDisplaySize()` at runtime 

> Please note that there is a **hard-coded** limit of 100 rows so if you provide a greater value it will be capped to 100 and floor to 0 (e.g. disable returned results display)

## Using the **SchemaGenerator**

**Achilles** provides a module **`achilles-schema-generator`** to help you generate
CQL schema scripts for your entities. More details **[here]**


[CRUD API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#crud
[DSL API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#dsl
[RAW API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#raw-queries
[Codec System]: https://github.com/doanduyhai/Achilles/wiki/Codec-System
[LWTCondition]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#lwtcondition
[Achilles JUnit test resource]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#test-resources
[Asynchronous Operations]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations
[here]: https://github.com/doanduyhai/Achilles/wiki/Schema-Generator
[Materialized View Mapping]: https://github.com/doanduyhai/Achilles/wiki/Materialized-View-Mapping
[Functions Mapping]: https://github.com/doanduyhai/Achilles/wiki/Functions-Mapping

[Inserting an entity]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#inserting-an-entity
[Inserting an entity as JSON]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#inserting-an-entity-as-json
[Updating all non-null fields for an entity]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#updating-all-non-null-fields-for-an-entity
[Updating a property for an entity using JSON]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#updating-a-property-for-an-entity-using-json
[Deleting an entity]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#deleting-an-entity
[Deleting an entity instance]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#deleting-an-entity-instance
[Deleting an entity by its id]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#deleting-an-entity-by-its-id
[Deleting a whole partition]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#deleting-a-whole-partition
[Deleting a property for an entity]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#deleting-a-property-for-an-entity
[Using the delete DSL]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#using-the-delete-dsl
[Using the delete DSL with JSON]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#using-the-delete-dsl-with-json
[Using the update DSL]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#using-the-update-dsl
[Finding entities with clustering columns]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#finding-entities-with-clustering-columns
[Find by partition key and clustering columns]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#find-by-partition-key-and-clustering-columns
[Indexed queries]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#indexed-queries
[Indexed query using native secondary index]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#indexed-query-using-native-secondary-index
[Indexed query using SASI]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#indexed-query-using-sasi
[Indexed query using DSE Search]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#indexed-query-using-dse-search
[Raw queries]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#raw-queries
[Native query using the RAW API]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#native-query-using-the-raw-api
[Typed query using the RAW API]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#typed-query-using-the-raw-api
[Iterating through a large set of entities]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#iterating-through-a-large-set-of-entities    
[Deleting entities with clustering columns]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#deleting-entities-with-clustering-columns
[Deleting all timeline tweets]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#deleting-all-timeline-tweets
[Deleting the whole partition using the CRUD API]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#deleting-the-whole-partition-using-the-crud-api
[Mapping UDT]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#mapping-udt
[Accessing Meta Classes for Encoding/Decoding functions]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#accessing-meta-classes-for-encodingdecoding-functions
[Asynchronous execution]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#asynchronous-execution
[Asynchronous for the CRUD API]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#asynchronous-for-the-crud-api
[Asynchronous for the DSL API]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#asynchronous-for-the-dsl-api
[Asynchronous for the RAW API]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#asynchronous-for-the-raw-api
[Getting the ExecutionInfo back]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#getting-the-executioninfo-back
[For the CRUD API]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#for-the-crud-api
[For the DSL API]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#for-the-dsl-api
[For the RAW API]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#for-the-raw-api
[Working with consistency level]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#working-with-consistency-level
[Defining consistency level statically]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#defining-consistency-level-statically
[Setting consistency level at configuration]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-consistency-level-at-configuration
[Setting consistency level at runtime]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-consistency-level-at-runtime
[Working with TTL]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#working-with-ttl
[Defining TTL statically]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#defining-ttl-statically
[Setting TTL at runtime]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-ttl-at-runtime
[Working with Timestamp]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#working-with-timestamp
[Working with Lightweight Transaction]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#working-with-lightweight-transaction
[LWT API]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#lwt-api
[LWT Result Listener]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#lwt-result-listener
[Using counter type]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#using-counter-type
[Using materialized views]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#using-materialized-views
[Mapping functions]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#mapping-functions
[Achilles as a simple object mapper]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#achilles-as-a-simple-object-mapper
[Simple object mapping]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#simple-object-mapping
[Getting native Session and Cluster object]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#getting-native-session-and-cluster-object
[Generating bound statements/query string from the APIs]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#generating-bound-statementsquery-string-from-the-apis
[Extract bound values from the APIs]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#extract-bound-values-from-the-apis
[Injecting schema name at runtime]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#injecting-schema-name-at-runtime
[Showing DDL logs]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#showing-ddl-logs
[Showing DML statements]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#showing-dml-statements
[Using the SchemaGenerator]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#using-the-schemagenerator
