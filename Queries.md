## Slice Query

### Presentation
 Slice queries in **Achilles** are designed to work along side with **[Clustered Entity]**.

 You can retrieve a clustered entity calling the `find()` method on an `PersistenceManager`, providing the compound primary key.

 You can also retrieve a list of clustered entities using the **Slice Query Builder**. Example

```java

    // Get all clustered entities having
    // 1. partition key 10L
    // 2. in descending order
    // 3. from clustering component 25 to clustering component 100 as bounds
    // 4. excluding start clustering component (25)
    // 5. limiting the returned values to maximum 50 entities/rows
    
    List<ClusteredEntity> entities = manager.sliceQuery(ClusteredEntity.class)
        .forSelect()
        .withPartitionComponents(10L)
        .fromClusterings(25)
        .toClusterings(100)
        .fromExclusiveToInclusiveBounds()
        .orderByDescending()
        .limit(50)
        .get();
```

 With the **Slice Query Builder** you can:

1. Retrieve a list of clustered entities
2. Get an iterator to iterate over a range of clustered entities, avoiding loading all of them at once in memory
3. Delete a range of clustered entities


 * There are 3 types of slice queries DSL: `forSelect()`, `forIterate()` and `forDelete()`
 * All slice queries always start with a partition key components. 
 * Clustering keys are optional and can be skipped. 
 * Default ordering is ASCENDING
 * Default bounding mode is INCLUSIVE BOUNDS 

<br/>
### API
Below are different **methods trees** for slice query builder

#### Simple clustered table

For the existing table

```sql
  CREATE TABLE article_rating (
      article_id uuid,
      rating int, // from 1 to 10
      date int, //format YYYYMMDDHHMMSS
      login text,
      comment text,
      PRIMARY KEY(article_id,rating,date));
```

##### Slice query with partition components only

Slice query

```java

    List<ArticleRating> articleRatings = manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .limit(20)
        .get();
```

Generated **CQL** query

```sql
    SELECT * FROM article_rating WHERE article_id=... ORDER BY rating ASC LIMIT 20 
``` 

<br/>

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .get(20);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... ORDER BY rating ASC LIMIT 20 
``` 

<br/>

Slice query

```java
    
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .get();
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... ORDER BY rating ASC 
``` 

<br/>

Slice query

```java
    
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .getOne();
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... ORDER BY rating ASC LIMIT 1
``` 
<br/>

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .orderByDescending()
        .getOne();
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... ORDER BY rating DESC LIMIT 1 
``` 

<br/>

Slice query


```java
  
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .getOneMatching(2,now);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... AND rating=2 AND date=... ORDER BY rating ASC LIMIT 1 
``` 

<br/>

Slice query

```java
  manager.sliceQuery(ArticleRating.class)
    .forSelect()
    .withPartitionComponents(articleId)
    .getFirstMatching(10,8, now);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... AND rating=8 AND date=... ORDER BY rating ASC LIMIT 10 
``` 

<br/>

Slice query

```java
    
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .getLastMatching(10, 8, now);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... AND rating=8 AND date=... ORDER BY rating DESC LIMIT 10 
``` 

##### Slice query with partition components and clustering keys

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .fromClusterings(2)
        .get(5);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... AND rating>=2 AND date=... ORDER BY rating ASC LIMIT 5 
``` 

<br/>

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .fromClusterings(2, now)
        .fromExclusiveToInclusiveBounds()
        .orderByDescending()
        .get(5);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... AND (rating,date)>(2,...) ORDER BY rating DESC LIMIT 5 
``` 

<br/>

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .fromClusterings(2, now)
        .toClusterings(4)
        .fromExclusiveToInclusiveBounds()
        .get(20);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... AND (rating,date)>(2,...) AND (rating)<=4 ORDER BY rating ASC LIMIT 20 
``` 

<br/>

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .withClusterings(2)
        .get(12);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... AND rating=2 ORDER BY rating ASC LIMIT 12 
``` 

##### Slice query with partition components and clustering keys IN

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forSelect()
        .withPartitionComponents(articleId)
        .withClusterings(2)
        .andClusteringsIN(now,tomorrow)
        .get();
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... AND rating=2 AND date IN (... , ...) ORDER BY rating ASC LIMIT 100 
``` 

##### Slice query for iteration
 
Slice query

```java
 
    final Iterator<ArticleRating> iterator = manager.sliceQuery(ArticleRating.class)
        .forIteration()
        .withPartitionComponents(articleId)
        .iterator(12);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... ORDER BY rating ASC LIMIT 100 
``` 

<br/>

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forIteration()
        .withPartitionComponents(articleId)
        .iteratorWithMatching(2);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... AND rating=2 ORDER BY rating ASC LIMIT 100 
``` 

<br/>

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forIteration()
        .withPartitionComponents(articleId)
        .fromClusterings(2, now)
        .toClusterings(4)
        .iterator(20);
```

Generated **CQL** query

```sql
SELECT * FROM article_rating WHERE article_id=... AND (rating,date)>=(2,...) AND (rating)<=4 ORDER BY rating ASC; 
``` 

##### Slice query for delete

Slice query

```java
    manager.sliceQuery(ArticleRating.class)
        .forDelete()
        .withPartitionComponents(articleId)
        .delete();
```

Generated **CQL** query

```sql
DELETE FROM article_rating WHERE article_id=... 
``` 

<br/>

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forDelete()
        .withPartitionComponents(articleId)
        .deleteMatching(2);
```

Generated **CQL** query

```sql
DELETE FROM article_rating WHERE article_id=... AND rating=2 
``` 

<br/>

Slice query

```java
  
    manager.sliceQuery(ArticleRating.class)
        .forDelete()
        .withPartitionComponents(articleId)
        .deleteMatching(2,now);
```

Generated **CQL** query

```sql
DELETE FROM article_rating WHERE article_id=... AND rating=2 AND date=... 
``` 

#### Clustered table with composite partition key

For the existing table

```sql
  CREATE TABLE messages (
    user_id bigint,
    year int, // format YYYY
    message_id timeuuid,
    interlocutor_user_id bigint,
    interlocutor_user_name text,
    content text,
    PRIMARY KEY((user_id,year),message_id));
```

<br/>

Slice query

```java
  
    manager.sliceQuery(MessageEntity.class)
        .forIteration()
        .withPartitionComponents(10L)
        .andPartitionComponentsIN(2013, 2014)
        .fromClusterings(february)
        .toClusterings(march)
        .fromInclusiveToExclusiveBounds()
        .iterator();
```

Generated **CQL** query

```sql
SELECT * FROM messages WHERE user_id=10 AND year IN (2013,2014) AND message_id>=february AND message_id<march ORDER BY message_id ASC; 
``` 

<br/>
### Returning proxified entities

 By default the slice query return a list of transient entities. If you wish to have proxified entities for dirty checking, 
 just call `withProxy()`:
 
```java
  
    manager.sliceQuery(MessageEntity.class)
        .forSelect()
        .withPartitionComponents(10L)
        .andPartitionComponentsIN(2013, 2014)
        .fromClusterings(february)
        .toClusterings(march)
        .withProxy()
        .get();
```

<br/>
### Clustering components validation rules

 For a set of clustering components to be valid provided for slice query, they should:

1. be non-null 
2. have no "hole" (null) between components
3. of correct type with regard to the declaring `@CompoundPrimaryKey` class

Let's consider the following compound primary key:

```java
    
    public class MyKey 
    {	
        @PartitionKey
        private Date partitionKey;
    
        @ClusteringColumn(1)
        private Long id;
    
        @ClusteringColumn(2)
        private String name;
        
        @ClusteringColumn(3)
        private UUID uuid;
    }
```

The following clustering components sets are valid:

- **{id=1L}**
- **{id=1L,name="test"}**
- **{id=1L,name="test",uuid='e39707f0-5a6c-11e2-ab85-685d43d1d7d3'}**

The following are not valid:

- **{null,name="test",null}**
- **{null,name="test",uuid='e39707f0-5a6c-11e2-ab85-685d43d1d7d3'}**
- **{id=1L,null,uuid='e39707f0-5a6c-11e2-ab85-685d43d1d7d3'}**

<br/>

## Native Query

### Usage

 It is possible to execute native CQL queries. The query execution is simply delegated by **Achilles** to the underlying Java driver and the returned rows are mapped into `List<TypedMap>`.

* Each element of the list represent one CQL row.
* The typed map is a custom type containing a collection of entries which represent the column name and column value for each row. More details about **[TypedMap]**
* The map entries are sorted by the order in which columns are declared in the projection clause of the query
* It is possible to use bind marker in the statement and provide the list of bound variables for the query. This relies on the **parameterized queries** feature of **Cassandra 2.0**
* It is also possible to provide a bound query created from a prepared statement. In this case **Achilles** will display only the statement string in the log, not the bound values
* It is possible to retrieve a list of **[TypedMap]** and the **[Paging State]** object encapsulated in the **[TypedMapsWithPagingState]** class

Example:

```java
        
        RegularStatement nativeQuery = select("name","name,age_in_years").from("UserEntity").where(in("id",asList(10,11)))";

        List<TypedMap> actual = manager.nativeQuery(nativeQuery).get();

        assertThat(actual).hasSize(2);

        TypedMap row1 = actual.get(0);
        TypedMap row2 = actual.get(1);

        assertThat(row1.<String>getTyped("name")).isEqualTo("Helen SUE");
        assertThat(row1.<Long>getTyped("age_in_years")).isEqualTo(35L);

        assertThat(row2.<String>getTyped("name")).isEqualTo("John DOO");
        assertThat(row2.<Long>getTyped("age_in_years")).isEqualTo(35L);

        // Parameterized native query
        String nativeQuery = "SELECT name,age_in_years FROM UserEntity WHERE id IN(?,?)";

        List<TypedMap> actual = manager.nativeQuery(nativeQuery,10L,11L).get();
```


<br/>
### Mapping of CQL functions

 In CQL, in the `SELECT` clause it is possible to use native functions. These are:

 1. `count(*)` or `count(1)`: counting the number of rows matching the selection predicate
 2. `ttl(column_name)`: time-to-live value of a given **column_name**. Value returned as `Long` type
 3. `writetime(column_name)`: timestamp value of a given **column_name**. Value returned as `Long` type
 4. `now()`: return current timestamp as version 1 `UUID` type
 5. `dateOf(column_name)`: date value of the given **column_name** column as `Date` type. The **column_name** type must be defined as `timeuuid` in Cassandra
 6. `unixTimestampOf(column_name)`: unix timestamp of the given **column_name** column as `Long` type. The **column_name** type must be defined as `timeuuid` in Cassandra

<br/>
> **All above functions cannot be applied on primary key/compound primary key column(s)**

<br/>
For each of the above function, the returned column name for native query is:

<center>
<table border="1">
	<thead>
		<tr>
			<th>CQL function</th>
			<th>Returned column name</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>`count(*)` or `count(1)`</td>
			<td>count</td>
		</tr>
		<tr>
			<td>`ttl(column_name)`</td>
			<td>ttl(column_name)</td>
		</tr>
		<tr>
			<td>`writetime(column_name)`</td>
			<td>writetime(column_name)</td>
		</tr>
		<tr>
			<td>`now()`</td>
			<td>now()</td>
		</tr>
		<tr>
			<td>`dateOf(column_name)`</td>
			<td>dateOf(column_name)</td>
		</tr>
		<tr>
			<td>`unixTimestampOf(column_name)`</td>
			<td>unixTimestampOf(column_name)</td>
		</tr>   
	</tbody>
</table>
</center>

<br/>
 Example:

```java

    Long id = RandomUtils.nextLong();
    UUID date = UUIDGen.getTimeUUID();
    
    session.execute("CREATE TABLE test_functions(id bigint PRIMARY KEY,date timeuuid)");
            session.execute("INSERT INTO test_functions(id,date) VALUES(" + id + "," + date + ")");
    
    RegularStatement query = select()
      .fcall("now").fcall("dateOf",column("date")).fcall("unixTimestampOf",column("date"))
      .from("test_functions")
      .where(eq("id",id));
    
    TypedMap result = manager.nativeQuery(query).first();
    
    session.execute("DROP TABLE test_functions");
    
    assertThat(result.get("now()")).isNotNull().isInstanceOf(UUID.class);
    assertThat(result.get("dateOf(date)")).isNotNull().isInstanceOf(Date.class);
    assertThat(result.get("unixTimestampOf(date)")).isNotNull().isInstanceOf(Long.class);
```

<br/>
### Using the paging state

```java

    final TypedMapsWithPagingState page1 = manager.nativeQuery(statement).getWithPagingState();
    final List<TypedMap> typedMaps1 = page1.getTypedMaps();
    final PagingState pagingState1 = page1.getPagingState();
    
    //Do something with typedMaps1
    
    //Re-inject the pagingState1 to fetch the 2nd page
    final TypedMapsWithPagingState page2 = manager.nativeQuery(statement)
                    .withPagingState(pagingState1)
                    .getWithPagingState();
   
```

 The paging state is useful to implement front-end side paging. Indeed the paging state can be serialized as a String and sent
to the front-end. For more details about the paging state and its limitations, please refer to **[Paging State]**


<br/>
## Typed Query

### Normal Typed Query

 Unlike native queries, typed queries map returned rows into managed entities. This is called a **typed query** because the query is typed by the returned entity type. Example:

```java

        RegularStatement query1 = select().from("MyEntity").limit(3);
        List<MyEntity> actual = manager.typedQuery(MyEntity.class, query1).get();

        //Parameterized typed query
        RegularStatement query2 = select().from("MyEntity").limit(bindMarker());
        List<MyEntity> actual = manager.typedQuery(MyEntity.class, query2,3).get();
```

> counter fields are **not loaded** for the returned entities. Invoking getter on counter fields will return **null**

 **Achilles** is acting as a super data mapper for native CQL queries. 

> Please note that the returned entities are in _managed_ state, meaning that you can invoke `update()`, `delete()` or `refresh()` on the manager. Only fields matching declared columns in the request are put into the entities

 There is a mandatory requirement though on typed queries compared to native queries: **the primary key or all components of compound primary key of the entity should be present in the projection clause of the query**. This requirement is necessary because returned entities are _managed_ by **Achilles**, thus needing the primary key to be present.

<br/>
### Proxified Typed Query

 You can ask **Achilles** to return **proxified** entities instead of transient entities, for dirty checking 

```java

        RegularStatement query = select().from("MyEntity").limit(3);
        List<MyEntity> actual = manager
            .typedQuery(MyEntity.class, query)
            .withProxy()
            .get();

```

<br/>
### Using the paging state

```java

    final EntitiesWithPagingState<ClusteredEntity> page1 =
        manager.typedQuery(ClusteredEntity.class, statement, partitionKey).getWithPagingState();
    final List<ClusteredEntity> entities1 = page1.getEntities();
    final PagingState pagingState1 = page1.getPagingState();
    
    //Do something with entities1
    
    //Re-inject the pagingState1 to fetch the 2nd page
    final EntitiesWithPagingState<ClusteredEntity> page2 =
        manager.typedQuery(ClusteredEntity.class, statement, partitionKey)
            .withPagingState(pagingState1)
            .getWithPagingState();
   
```

 The paging state is useful to implement front-end side paging. Indeed the paging state can be serialized as a String and sent
to the front-end. For more details about the paging state and its limitations, please refer to **[Paging State]**


<br/>
## Indexed Query

**Achilles** offers a limited support for querying on secondary indices. Only one **EQUALITY** clause using one secondary index is allowed for query.

Such restrictions rationale is because query on several secondary indices or with **INEQUALITY** clause do not have predictable performance and **Achilles** only exposes API for best use-cases. You can always fall-back to **typed query/native query** for complex queries with secondary indices.

Suppose we have the following entity mapping with secondary index:

```java

    @Entity
    public class UserEntity {
    
        @PartitionKey
        private Long id;

        @Column
        @Index(name = "user_name_index")
        private String name;
                
        ...
    }
```

To query with secondary index, **Achilles** exposes the `<T> TypedQueryBuilder<T> indexedQuery(Class<T> entityClass, IndexCondition indexCondition)` method on the **`PersistenceManager`**

```java

    // Retrieve all users having name as 'John' using 
    // secondary index set on the 'name' column
    List<UserEntity> = manager.indexedQuery(UserEntity.class, new IndexCondition("name","John")).get();
    
```


Behind the scene, **Achilles** just generate the plain CQL statement with the WHERE clause using the **[Index Condition]** (here, `WHERE name = 'John'`) and return it wrapped in a typed query. No magic there.

It is not possible to use secondary index with slice queries. Again, you can fall-back to **typed query/native query** for such queries 

[Clustered Entity]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#clustered-entity
[Index Condition]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#indexcondition
[TypedMap]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#typedmap
[Paging State]: http://datastax.github.io/java-driver/features/paging/#saving-and-reusing-the-paging-state
[TypedMapsWithPagingState]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#typedmapswithpagingstate 