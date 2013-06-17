 For bean mapping, only **field-based access type** is supported by **Achilles**. Furthermore, there is no default mapping for fields. If you want a field to be mapped, you must annotate it with *@Column* or *@JoinColumn*. All fields that are not annotated by either annotationsis considered transient by **Achilles**

## Common rules

 **Achilles** maps an entity into a **Cassandra** column family. Each row represents an instance of the entity and each column represents a field.
  
### Entity matching
* **Achilles** entities must conform to _JavaBean convention_ with respect to accessors.
* A java bean is candidate to be an **Achilles** entity if it is annotated with **@Entity/@Table** or both
* All entities must implements the `java.io.Serializable` interface and declare an public static _serialVersionUID_ field of type `long` or `java.lang.Long`
* All entities must have at least one field annotated with **@Id**. This represents the entity primary key and maps to **Cassandra** partition key


### Column family name

* If the attribute _name_ is provided by the **@Table** annotation, it will be used as column family in **Cassandra** for the entity
* Otherwise, the column family name is derived from the entity class name (not fully qualified name) by replacing all **"."** characters by **"_"**

In any case, the provided or derived column family name should match the regexp pattern : `[a-zA-Z0-9_]{1,48}`

> The limitation to 48 characters comes from **Cassandra** restriction on column family name size

Examples:

```java
@Entity
public class MyBean implements Serializable
{
	public static final long serialVersionUID = 1L;
	
	@Id
	private Long id;
	...
} 
```
Inferred column family name = **MyBean**

```java
@Entity
@Table(name = "another_bean")
public class AnotherBean implements Serializable
{
	public static final long serialVersionUID = 1L;

	@Id
	private Long id;
	...
} 
```
Inferred column family name = **another_bean**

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
			<td>Object</td>
			<td>StringSerializer</td>
		</tr>

	</tbody>
</table>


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

### Un-mapped fields

 It is possible to have values stored in **Cassandra** that is not mapped to any field/property of the entity.
In this case **Achilles** will simply ignore them

## Collection and Map support

 For collection and maps, **Achilles** relies on Composite types to support them with the Thrift version. 
 The first component represents the column name and the second component represents:

1.  _index_ of the element for a **List**
2.  _element hashCode_ for a **Set**
3.  _key hashCode_ for a **Map**

 With CQL3, collection and maps are supported natively so there is nothing special to do for **Achilles**

Example:

```java
	...
	@Column
	private List<String> adresses;
	...
```

## WideMap type

* All fields of **WideMap** type are lazy by nature. In fact a **WideMap** field should be used only as proxy object to interact with **Cassandra** wide rows. 
* It is not mandatory to define a setter on fields of **WideMap** type
* The attribute _table_ is mandatory on the **@Column/@JoinColumn** annotation. Under the hood **Achilles** will create a dedicated column family with this name to support the **WideMap** structure
* **Achilles** raises an `UnsupportedOperationException` upon invocation of setter on **WideMap** type. Since this type is a proxy type, it is not sensible to invoke getter on it. For more details, see **[WideMap API]**
 
Example:
```java
	...
	@Column(table="topics_ranking")
	private WideMap<Integer,String> topicsRanking;
	...
```

* **Achilles** does support join **WideMap**. It is achieved by putting **@JoinColumn** on a **WideMap** field

Example:
```java
	...
	@OneToMany
	@JoinColumn(table="friends")
	private WideMap<Integer,UserEntity> friends;
	...
```

## Counter type

* All fields of **Counter** type are lazy by nature. In fact a **Counter** field should be used only as proxy object to interact with **Cassandra** counters. 
* It is not mandatory to define a setter on fields of **Counter** type
* **Achilles** raises an `UnsupportedOperationException` upon invocation of setter on **Counter** type. Since this type is a proxy type, it is not sensible to invoke getter on it. For more details, see **[Counters]**

Example:
```java
	...
	@Column
	private Counter tweetsCount;
	... 
```
## Consistency Level

* Consistency levels can be defined on the entity or a field using the **@Consistency** annotation
* Consistency levels defined on the entity apply to all fields except join columns and fields of **WideMap/Counter** types
* Only **WideMap** and **Counter** fields accept custom consistency levels

Example:

```java
@Entity
@Table(name="user_tweets")
@Consistency(read = QUORUM, write = ALL)
public class UseEntity implements Serializable {

	public static final long serialVersionUID = 1L;

	@Id
	private Long id;

	@Column
	private String name;

	@Column(name="user_tweets")
	@Consistency(read = ONE, write = QUORUM)
	private WideMap<UUID,String> userTweets;

	@Column
	@Consistency(read = ONE, write = ONE)
	private Counter tweetsCount;
	...
}
```
 In the above example:

 * the entity is read using **QUORUM** and persisted with **ALL** consistency levels
 * the _userTweets_ wide map is read using **ONE** and persisted with **QUORUM** consistency levels
 * the _tweetCount_ counter is read and persisted using **ONE** consistencyconsistency levels

## WideRow

 Apart from entity mapping, **Achilless** does also support **Cassandra** wide row structures. A wide row is mapped in **Achilles** as:

* An entity with the **@WideRow** annotation
* The entity has only 2 mapped fields
    1. Primary key mapped with **@Id**
    2. One unique **WideMap** field that maps directly to the wide row structure
* If a Wide row entity contains more than the above mentionned fields, **Achilles** will throw an `AchillesBeanMappingException` during entities discovery.
* The **@Column** annotation on the **WideMap** should not declare any _table_ attribute. Indeed **Achilles** maps this **WideMap** structure to the column family created for the wide row entity. 

Example:
```java
@Entity
@Table(name="user_tweets")
@WideRow
public class UserTweetsEntity implements Serializable {

	public static final long serialVersionUID = 1L;

	@Id
	private Long id;

	@Column
	private WideMap<UUID,String> userTweets;
}
```
In the above exaple, the column family supporting the _userTweets_  structure is **"user_tweets"**.

[Join columns]: https://github.com/doanduyhai/Achilles/wiki/Join-Columns-&-Cascading
[WideMap API]: https://github.com/doanduyhai/Achilles/wiki/WideMap-API
[Counters]: https://github.com/doanduyhai/Achilles/wiki/Counters