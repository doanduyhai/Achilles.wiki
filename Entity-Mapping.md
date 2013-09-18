 For bean mapping, only **field-based access type** is supported by **Achilles**. Furthermore, there is no default mapping for fields. If you want a field to be mapped, you must annotate it with *@Column* or *@JoinColumn*. All fields that are not annotated by either annotationsis considered transient by **Achilles**
<br/>
## Common rules

 **Achilles** maps an entity into a **Cassandra** column family/table. Each row represents an instance of the entity and each column represents a field.

 For clustered entities, each tuple of (partition key,clustereting keys ...) represent a logical row although it translates into distinct columns by the underlying storage engine.
  
### Entity matching
* **Achilles** entities must conform to _JavaBean convention_ with respect to accessors.
* A java bean is candidate to be an **Achilles** entity if it is annotated with **@Entity/@Table** or both
* All entities must have at least one field annotated with **@Id** or **@EmbeddedId**. This represents the entity primary key and maps to **Cassandra** partition key/compound key

<br/>
### Table name/Column family name

* If the attribute _name_ is provided by the **@Table** annotation, it will be used as table/column family name in **Cassandra** for the entity
* Otherwise, the table/column family name is derived from the entity class name (not fully qualified name) by replacing all **"."** characters by **"_"**

In any case, the provided or derived table/column family name should match the regexp pattern : `[a-zA-Z0-9_]{1,48}`

> The limitation to 48 characters comes from **Cassandra** restriction on column family name size

Examples:

```java
@Entity
public class MyBean
{
	@Id
	private Long id;
	...
} 
```
Inferred table/column family name = **MyBean**

```java
@Entity
@Table(name = "another_bean")
public class AnotherBean 
{
	@Id
	private Long id;
	...
} 
```
Inferred table/column family name = **another_bean**
<br/>
### Field mapping

* A field is managed by **Achilles** if it is annotated with **@Column/@JoinColumn**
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
			<td>ByteBuffer</td>
			<td>ByteBufferSerializer</td>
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
Any object that does not belong to supported native types will be serialized as String by **Achilles** using Jackson Mapper library. For more details on Object serialization, see **[JSON Serialization]**

<br/>
##### Column name

* By default, the column name in **Cassandra** is the same as the entity field name.
* The column name in **Cassandra** can be overriden by providing the _name_ attribute on the **@Column/@JoinColumn** annotation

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
##### Lazy/Eager loading

* By default, all fields are fetched eargerly by **Achilles** 
* To enable lazy loading, you can annotated a field with the **@Lazy** annotation. This annotation is custom and not a JPA standard one

Example:

```java
	...
	@Lazy
	@Column
	private DomainModel model;
	...
```
 The domain model will be loaded by **Achilles** only upon getter invocation

<br/><br/>
##### Join columns

* All fields annotated with **@JoinColumn** are join columns. Join columns are lazy by nature. It is not possible to force **Achilles** to load them eagerly
* Jpa annotations **@OneToOne/@OneToMany/@ManyToOne/@ManyToMany** are optional on join columns. When present, only the _cascade_ attribute is taken into account.
* **Achilles** performs no consistency check on the semantic of **@OneToOne/@OneToMany/@ManyToOne/@ManyToMany** annotations. They are only used to fet the cascade type
* JPA cascade types supported **Achilles** :
   1. CascadeType.PERSIST
   2. CascadeType.MERGE
   3. CascadeType.REFRESH
   4. CascadeType.ALL   
* CascadeType.REMOVE is not supported as per design. See **[Join columns]** for the rationale   

Example:
```java
	...
	@OneToOne(cascade= CascadeType.PERSIST)
	@JoinColumn
	private List<UserEntity> friends;
	...
```
 The above _friends_ field is a join column and is fetched lazily by **Achilles**. 

> Please note that the **@OneToOne** semantic is wrong since the field is of collection type. Correct JPA annotation would be **@OneToMany** or **@ManyToMany**. However this annotation is perfectly fine for **Achilles** since only the _cascade_ attribute matters

<br/>
### Un-mapped fields

 It is possible to have values stored in **Cassandra** that is not mapped to any field/property of the entity.
In this case **Achilles** will simply ignore them

<br/><br/>
## Collection and Map support

 For collection and maps, **Achilles** relies on Composite types to support them with the **Thrift** version. 

 With **CQL3**, collection and maps are supported natively so there is nothing special to do for **Achilles**

Example:

```java
	...
	@Column
	private List<String> adresses;
	...
```
<br/>
## Enum type

 **Achilles** does support enum types. **Enums** are serialized for now as String using the `name()` method. Consequently, the ordering for enum types is based on their name, and not their natural ordering in Java (based on declaration order).

 This is an important detail and can be a gotcha if you don't pay attention while working with **[Slice Queries]** and compound primary keys having enums as component.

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

* Consistency levels can be defined on the entity or a field using the **@Consistency** annotation
* Consistency levels defined on the entity apply to all fields except join columns and fields of **Counter** types
* Only **Counter** fields accept custom consistency levels

Example:

```java
@Entity
@Table(name="user_tweets")
@Consistency(read = QUORUM, write = ALL)
public class UseEntity {

	@Id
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

 * the entity is read using **QUORUM** and persisted with **ALL** consistency levels
 * the _tweetCount_ counter is read and persisted using **ONE** consistencyconsistency levels

<br/>
## Clustered Entity

 Apart from classic entity mapping, **Achilless** does also support **Cassandra** wide row structures. For this you need to define a clustered entity.

 A **clustered entity** is an entity having an `@EmbeddedId` field representing a compound primary key. The embeddedId class should exposes at least 2 fields annotated with the `@Order` annotation, defining the respective clustering components and partition key.  


Example:
```java
@Entity
public class TimelineEntity {

	@EmbeddedId
	private CompoundKey id;

	@Column
	private String> tweetContent;

	public static class CompoundKey 
	{
		@Order(1)
		private Long userId;

		@Order(2)
		private UUID tweetId;

	}
}
```
In the above exaple, the TimelineEntity has:

1. A partition key `userId` of type `Long`
2. A clustering key `tweetId` of type `UUID`
3. A value `tweetContent` of type `String`

This entity definition will translate into **CQL** table definition as:

<pre>
CREATE TABLE TimeLineEntity (

	userid bigint,

	tweetid uuid,

	tweetcontent text,

	PRIMARY KEY (userid,tweetid)

)
</pre>

> The field annotated with `@Order(1)` is the **partition key**. Remaining fields annotated with `@Order(n)` where n>=2 are **clustering components**.

> The `@Order(n)` index *n* is 1-based (starts at 1) and not 0-based

> Please notice that column names are **case-insensitive** in CQL3

<br/>
For the **Thrift** version, the column family is
<pre>
create column family TimeLineEntity 
	with key_validation_class = 'org.apache.cassandra.db.marshal.LongType'
	and comparator = 'CompositeType(org.apache.cassandra.db.marshal.UUIDType)'
	and default_validation_class = UTF8Type
</pre>

> For the **Thrift** implementation, clustered entities cannot have more that one column except primary/compoud primary key(s). **CQL** does not suffers such limitation because clustered entities are supported natively

<br/>
## Value-less Entity

 **Achilles** does support entity with only `@Id`/`@EmbeddedId` fields. They are called **value-less** entities. A common use case for value-less entitie is indexing data.


[Slice Queries]: https://github.com/doanduyhai/Achilles/wiki/Queries#slice-query
[Join columns]: https://github.com/doanduyhai/Achilles/wiki/Join-Columns-&-Cascading
[Counters]: https://github.com/doanduyhai/Achilles/wiki/Counters
[JSON Serialization]: https://github.com/doanduyhai/Achilles/wiki/JSON-Serialization