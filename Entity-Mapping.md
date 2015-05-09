 For bean mapping, only **field-based access type** is supported by **Achilles**. Furthermore, there is no default mapping for fields. If you want a field to be mapped, you must annotate it with **`@Column`** / **`@PartitionKey`** / **`@ClusteringColumn`** / **`@CompoundPrimaryKey`**. All fields that are not annotated by either annotations is considered transient by **Achilles**
<br/>
## Common rules

 **Achilles** maps an entity into a **Cassandra** column family/table. Each row represents an instance of the entity and each column represents a field.

 For clustered entities, each tuple of (partition key, clustereting keys ...) represent a logical row although it translates into distinct columns by the underlying storage engine.
  
### Entity matching
* **Achilles** entities must conform to _JavaBean convention_ with respect to accessors.
* A Java bean is candidate to be an **Achilles** entity if it is annotated with **`@Entity`**
* All entities must have at least one field annotated with **`@PartitionKey`** or **`@CompoundPrimaryKey`**. This represents the entity primary key and maps to **Cassandra** partition key/compound primary key
* All entities must have a public constructor so that initialization block will be invoked when instantiated by **Achilles**

<br/>
### Table name/Column family name

* If the attribute _table_ is provided by the **`@Entity`** annotation, it will be used as table/column family name in **Cassandra** for the entity
* Otherwise, the table/column family name is derived from the entity class name (not fully qualified name) by replacing all **"."** characters by **"_"**

In any case, the provided or derived table/column family name should match the regexp pattern : `[a-zA-Z0-9_]{1,48}`

> The limitation to 48 characters comes from **Cassandra** restriction on column family name size

Examples:

```java
@Entity
public class MyEntity
{
	@PartitionKey
	private Long id;
	...
} 
```
Inferred table/column family name = **MyEntity**

```java
@Entity(table = "another_entity")
public class AnotherEntity 
{
	@PartitionKey
	private Long id;
	...
} 
```
Inferred table/column family name = **another_entity**
<br/>
### Field mapping

* A field is managed by **Achilles** if it is annotated with **`@Column`** / **`@PartitionKey`** / **`@ClusteringColumn`** / **`@CompoundPrimaryKey`**
* For a compound primary key, a field is managed by **Achilles** if it is annotated by **`@PartitionKey`** / **`@ClusteringColumn`** 
* Below is the mapping between Java types and **Cassandra** serializers by **Achilles**:

<table border="1">
	<thead>
		<tr>
			<th>Java type</th>
			<th>Cassandra serializers</th>
		</tr>
	</thead>
	<tbody>

		<tr>
			<td>byte[]</td>
			<td>ByteArraySerializer</td>
		</tr>
		<tr>
			<td>ByteBuffer</td>
			<td>ByteBufferSerializer</td>
		</tr>
		<tr>
			<td>Boolean/boolean</td>
			<td>BooleanSerializer</td>
		</tr>
		<tr>
			<td>Date</td>
			<td>DateSerializer</td>
		</tr>
		<tr>
			<td>Double/double</td>
			<td>DoubleSerializer</td>
		</tr>
		<tr>
			<td>Character</td>
			<td>CharSerializer</td>
		</tr>
		<tr>
			<td>Float/float</td>
			<td>FloatSerializer</td>
		</tr>
		<tr>
			<td>BigInteger</td>
			<td>BigIntegerSerializer</td>
		</tr>
		<tr>
			<td>Integer/int</td>
			<td>IntegerSerializer</td>
		</tr>
		<tr>
			<td>Long/long</td>
			<td>LongSerializer</td>
		</tr>
		<tr>
			<td>Short/short</td>
			<td>ShortSerializer</td>
		</tr>
		<tr>
			<td>String</td>
			<td>StringSerializer</td>
		</tr>
		<tr>
			<td>UUID</td>
			<td>UUIDSerializer</td>
		</tr>
		<tr>
			<td>enum</td>
			<td>StringSerializer</td>
		</tr>
		<tr>
			<td>Object</td>
			<td>StringSerializer</td>
		</tr>

	</tbody>
</table>

<br/>
Any object that does not belong to supported native types will be serialized as String by **Achilles** using **Jackson Mapper** library. For more details on Object serialization, see **[JSON Serialization]**

<br/>
##### Column name

* By default, the column name in **Cassandra** is the same as the entity field name.
* The column name in **Cassandra** can be overridden by providing the _name_ attribute on the **`@Column`** annotation. 

> On **`@PartitionKey`* / **`@ClusteringColumn`** fields, you can override the column name by adding a **`@Column`** annotation.

Examples:

```java
	...
	@Column
	private String name;
	...
```

Column name in **Cassandra** = **name**


```java
	...
	@Column(name="age_in_year")
	private Integer age;
	...
```
Column name in **Cassandra** = **age_in_year**


<br/>
<br/>

### Un-mapped fields

 It is possible to have values stored in **Cassandra** that is not mapped to any field/property of the entity.
In this case **Achilles** will simply ignore them

<br/><br/>
## Static columns

Since **Cassandra** 2.0.6 it is possible to define **static columns**. A static column is a column which is related to the partition key(s).
There is only one distinct value of static column per partition key.
 
Consequently it is only possible to define static column within a **clustered entity** (see below)

To define a static column, you just need to set the **`staticColumn`** attribute to **true** on the **`@Column`** annotation
 
```java
  ...
  @Column(staticColumn = true)
  private Integer age;
  ...
```
 
> Remark: it is not possible to define a **clustered counter entity** with only static counter columns. 


<br/><br/>
## Collection and Map support

 With **CQL**, collection and maps are supported natively so there is nothing special to do for **Achilles**

Example:

```java
	...
	@Column
	private List<String> addresses;
	...
```

 In the **CQL** semantics, a **null** collection/map or an **empty** collection/map is equivalent. This is not the case in Java.
To avoid null check in client code, you can add the **`@EmptyCollectionIfNull`** annotation on the collection/map. This way when deserializing values
from **Cassandra**, **Achilles** will instanciate an empty collection/map instead of **`null`**   
  
<br/>
## Enum type
 Let's consider the following enums

```java

   public enum Country {  
        USA, CANADA, FRANCE, UNITED_KINGDOM, GERMANY ...
    }
    
    public enum Pricing {
        PREMIUM, VALUE, ECONOMIC ...
    }

```

 **Achilles** does support enum types using the **`@Enumerated`** annotation. By default enums are serialized as String using the `name()` method. 
 **Consequently, the ordering for enum types is based on their name, and not their natural ordering in Java (based on declaration order).**
 
```java

    @Column(name = "pricing")
    @Enumerated  // or @Enumerated(Encoding.NAME)
    private Pricing pricing;

```
 

 This is an important detail and can be a gotcha if you don't pay attention while working with **[Slice Queries]** and compound primary keys having enums as component.
 
 **Achilles** also lets you serialize the enums using their ordinal. In this case, you must change the value to **`Encoding.ORDINAL`**
 
```java

    @Column(name = "pricing")
    @Enumerated(Encoding.ORDINAL)
    private Pricing pricing;

``` 

 The **`@Enumerated`** annotation also works on collections & maps.
  
```java

    @Column(name = "pricings")
    @Enumerated(Encoding.NAME)
    private List<Pricing> pricings;
    
    @Column(name = "pricing_per_country")
    @Enumerated(key = Encoding.ORDINAL, value = Encoding.NAME)
    private Map<Country, PricingType> pricingPerCountry;    

```   

 On collections, the **`@Enumerated`** annotation applies to the `value` of the collection. For maps, you can use the `key` attribute to specify map keys encoding
 
> Please note that when **Achilles** encounters an enum without the **`@Enumerated`** annotation (on simple value, collections or maps), it will encode it using the name. This is the default behavior
 
<br/>
## Counter type

* All fields of **Counter** type are lazy by nature. In fact a **Counter** field should be used only as proxy object to interact with **Cassandra** counters. 
* **Achilles** raises an `UnsupportedOperationException` upon invocation of setter of **Counter** type on a proxified entity. Since this type is a proxy type, it is not sensible to invoke getter on it. 
* It is possible to initialize a **Counter** value on a transient entity using the provided **Counter Builder**. In this case, calling setting on Counter field is sensible.

Example:
```java
	...
	@Column
	private Counter tweetsCount;
	... 
```

For more details, see **[Counters]**

<br/>
## Consistency Level

* Consistency levels can be defined on the entity using the **`@Consistency`** annotation. This applies to all fields
* Consistency levels can be overriden on **Counter** fields and only those fields
* Consistency levels can be overriden at runtime

Example:

```java
@Entity(table = "user_tweets")
@Consistency(read = QUORUM, write = QUORUM)
public class UseEntity {

	@PartitionKey
	private Long id;

	@Column
	private String name;

	@Column
	@Consistency(read = ONE, write = ONE)
	private Counter tweetsCount;
	...
}
```
 
 In the above example:

 * the entity is read using **QUORUM** and inserted using **QUORUM** consistency levels
 * the _tweetCount_ counter is read and inserted using **ONE** consistency levels

<br/>
## Clustered Entity

 Apart from classic entity mapping, **Achilles** does also support **Cassandra** wide row structures. For this you need to define a clustered entity.

 A **clustered entity** is an entity having an **`@CompoundPrimaryKey`** field representing a compound primary key. 
 The **`@CompoundPrimaryKey`** class should exposes at least 2 fields annotated with either **`@PartitionKey`** or **`@ClusteringColumn`** annotations, defining the respective partition keys and clustering columns.  


Example:

```java
@Entity
public class TimelineEntity {

	@CompoundPrimaryKey
	private CompoundKey id;

	@Column
	private String> tweetContent;

	public static class CompoundKey 
	{
		@PartitionKey
		private Long userId;

        //First clustering column
		@ClusteringColumn(1)
		private UUID tweetId;

        //Second clustering column
		@ClusteringColumn(2)
		private Long authorId;
	}
}
```

In the above example, the **`TimelineEntity`** has:

1. A partition key `userId` of type `Long`
2. A first clustering column `tweetId` of type `UUID`
2. A second clustering column `authorId` of type `Long`
3. A value `tweetContent` of type `String`

This entity definition will translate into **CQL** table definition as:

<pre>
CREATE TABLE TimeLineEntity (

	userid bigint,

	tweetid uuid,
	
	authorid bigint,

	tweetcontent text,

	PRIMARY KEY ((userid),tweetid, authorid)

)
</pre>

> Please notice that column names are **case-insensitive** in CQL

<br/><br/>
## Composite Partition Key
It is possible to define composite partition keys with **Achilles**. First you need to define a compound primary key class with **`@CompoundPrimaryKey`**, then use the **`@PartitionKey`** annotation on each component which is part of the composite partition key.

> It is possible to define a composite partition key on normal or clustered entity

<br/>
**Non clustered entity with composite partition key**

```java
@Entity
public class EntityWithCompositePartitionKey {

	@CompoundPrimaryKey
	private CompositePartitionKey id;

	...

	public static class CompositePartitionKey 
	{
		@PartitionKey(1)
		private Long id;

		@PartitionKey(2)
		private String type;
	}
}
```

This entity definition will translate into **CQL** table definition as:

<pre>
CREATE TABLE EntityWithCompositePartitionKey (

	id bigint,

	type text,
	
	...,

	PRIMARY KEY ((id,type))

)
</pre>

<br/>
**Clustered entity with composite partition key**

```java
@Entity
public class EntityWithCompositePartitionKey {

	@CompoundPrimaryKey
	private CompositePartitionKey id;

	...

	public static class CompositePartitionKey 
	{
		@PartitionKey(1)
		private Long id;

		@PartitionKey(2)
		private String type;

		@ClusteringColumn
		@TimeUUID
		private UUID date; // this is the clustering component
	}
}
```

This entity definition will translate into **CQL** table definition as:

<pre>
CREATE TABLE EntityWithCompositePartitionKey (

	id bigint,

	type text,
	
	date timeuuid,
	
	...,

	PRIMARY KEY ((id,type), date)

)
</pre>

> **Achilles** supports inheritance of **`@CompoundPrimaryKey`** classes.

<br/>
## Value-less Entity

 **Achilles** does support entity with only **`@PartitionKey`** / **`@CompoundPrimaryKey`** fields. They are called **value-less** entities. A common use case for value-less entities is indexing data.

<br/>
## Time UUID

To map a Java `UUID` type to **Cassandra** `timeuuid` type, you need to add the **`@TimeUUID`** annotation on the target field.

<br/>
## Secondary Index

**Achilles** provides limited support for secondary indices. To add a secondary index on a column, use the **`@Index`** annotation. For more information on the usage, check **[here]**

<br/>
## Inheritance strategy

**Achilles** does support mapping inheritance. Right now the strategy is **one table per class**. This is the most natural and straightforward strategy for inheritance.

> There may be support for **single table with discriminator column** inheritance strategy in the future **if it makes senses** and **if there is enough relevant use cases**.

Examples:

**Case 1**: 

```java
@Entity(table = "parent")
public class ParentEntity {
  @PartitionKey 
  private Long id;

  @Column
  private String name;
}

@Entity(table = "child")
public class ChildEntity extends ParentEntity {
  @Column
  private String type;
}
```

 With the above example, **Achilles** will create the following tables:

```sql
CREATE TABLE parent(
  id bigint PRIMARY KEY,
  name text
);

CREATE TABLE child(
  id bigint PRIMARY KEY,
  name text,
  type text
);
```

**Case 2**:

```java
public class ParentEntity {
  @PartitionKey 
  private Long id;
}

@Entity(table = "child1")
public class Child1Entity extends ParentEntity {
  @Column
  private String name;
}


@Entity(table = "child2")
public class Child2Entity extends ParentEntity {
  @Column
  private String type;
}
```

 For this case, **Achilles** will create the following tables:

```sql
CREATE TABLE child1(
  id bigint PRIMARY KEY,
  name text
);

CREATE TABLE child2(
  id bigint PRIMARY KEY,
  type text
);
```

**Achilles** also supports inheritance for **`@CompoundPrimaryKey`** classes.

Example:

```java
	
	public class CompounPK {
	
	  @PartitionKey
	  private Long userId;
	  
	}
	
	@Entity
	public Timeline {
	  
	  @CompoundPrimaryKey 
	  private TimelineKey id;
	  
	  @Column
	  private String tweetContent;
	  
	  
	  public static class TimelineKey extends CompounPK {}
	  
	}
	
	@Entity
	public Friendline {
	  
	  @CompoundPrimaryKey 
	  private FrienlineKey id;
	  
	  @Column
	  private User friend;
	  
	  
	  public static class FriendlineKey extends CompounPK {
	  
		@ClusteringColumn
		private String friendLogin;
	  
	  }
	}
```

Resulting DDL script:

```sql

CREATE TABLE timeline (
  userid bigint,
  tweetcontent text,
  PRIMARY KEY(userid));
  

CREATE TABLE timeline (
  userid bigint,
  friendlogin text,
  friend text, // serialized to JSON
  PRIMARY KEY(userid,friendlogin));
```


<br/>
## Naming Strategy

You can define a strategy to transform the keyspace name, table name and column name defined on your entities. Available strategies are:

<ul>
    <li><strong>SNAKE_CASE</strong>: transform all schema name using <a href="http://en.wikipedia.org/wiki/Snake_case" target="blank_">snake case</a></li>
    <li><strong>CASE_SENSITIVE</strong>: enclose the name between double quotes (") for escaping the case</li>
    <li><strong>LOWER_CASE</strong>: transform the name to lower case</li>
</ul>

The naming strategy can be defined at 2 places, by their ascending order of priority:

<ol>
    <li>globally using the configuration parameter <strong>NAMING_STRATEGY</strong>: this strategy will apply to all entities</li>
    <li>locally on each class using the <strong>@Strategy</strong> annotation</li>
</ol>

However, all those strategies are overriden if you set the name on the column manually using the `name` attribute of the **`@Column`** annotation

<strong><u>Naming Strategy priority</u></strong>

<table border="1">
	<thead>
		<tr>
			<th>Priority</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Low</td>
			<td>Global naming strategy defined by configuration</td>
		</tr>
		<tr>
			<td>Normal</td>
			<td>Locally on each entity using the <strong>@Strategy</strong> annotation</td>
		</tr>
		<tr>
			<td>High</td>
			<td>Defined using the <em>name</em> attribute on the <strong>@Column</strong> annotation</td>
		</tr>
	</body>
</table>

Example:

```java

	@Entity(keyspace="myKeyspace", table="myTable)
	@Strategy(naming = NamingStrategy.SNAKE_CASE)
	// final keyspace name will be transformed to 'my_keyspace' and table name to 'my_table'
	public class MyBean 
	{
		@PartitionKey
		private Long id;	
		
		@Column
		private String firstName;  //column name transformed to 'first_name'
		
		@Column(name = "misc")
		private String customInfo; //column name will be 'misc' because name defined on @Column will override any NamingStrategy
		...
	
```

[Slice Queries]: https://github.com/doanduyhai/Achilles/wiki/Queries#slice-query
[Join columns]: https://github.com/doanduyhai/Achilles/wiki/Join-Columns-&-Cascading
[Counters]: https://github.com/doanduyhai/Achilles/wiki/Counters
[JSON Serialization]: https://github.com/doanduyhai/Achilles/wiki/JSON-Serialization
[here]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Annotations#index
