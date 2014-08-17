 For bean mapping, only **field annotation** (as opposed to **getter/setter annotation**) is supported by **Achilles**. Furthermore, there is no default mapping for fields. If you want a field to be mapped, you must annotate it with **`@Column`** / **`@Id`** / **`@EmbeddedId`**. All fields that are not annotated by either annotations are considered transient by **Achilles**
 
 Below is a list of all **Achilles** annotations. 

<br/> 
#### @Entity

 Indicates that an entity is candidate for persistence. By default **Achilles** creates a table whose name is the **short class name** of the entity. 
 If you want to define a specific table name, set the `table` attribute.
 If you want to define a specific comment on this table when **Achilles** generates the DDL script, set the `comment` attribute. Please note that all simple quotes ' in the comment will be escaped according to the **CQL3** syntax
 
 Example:
 
```java
@Entity(table="users", comment = "table for users")
public class User 
{
	...
	...
}
```

<br/>
>	**Please note that Cassandra limits the column family name to 48 characters max (because of limitations in Windows for file path max lengths)**

<br/>	
#### @Id

Indicates a field to be mapped as the primary key for the entity. The primary key can be of any type, even a plain POJO. When the `name` attribute of **`@Id`** is given, the field will be mapped to this name. Otherwise the field name will be used.

 For non **[Clustered Entity]**, the primary key also corresponds to partition key.

<br/>   
#### @EmbeddedId

Indicates a field to be mapped as a compound primary key for an **clustered** entity. A valid compound primary key should be a POJO having at least 2 fields representing primary key components. When the `name` attribute of **`@EmbeddedId`** is given, the field will be mapped to this name. Otherwise the field name will be used.

 The first component is the partition key, the remaining components are the clustering keys.

 For more details, see **[Clustered Entity]** 

<br/>
#### @Column

Indicates a field to be mapped by **Achilles**. When the `name` attribute of **`@Column`** is given, the field
 will be mapped to this name. Otherwise the field name will be used.

 Example:

```java
@Column(name = "age_in_years")
private Long age; 
``` 

 To define a **[static column]**, just set the attribute **`staticColumn`** to `true`:

```java
@Column(staticColumn = true)
private String name; 
``` 
 

<br/>
#### @Order

 This annotation is used to define components for compound primary keys. It should be used in a class which is an **`@EmbeddedId`** for an entity.

 If you want to store the data in reversed order on disk in SSTables, set the attribute `reversed` to **true**

> Please note that you can only set `reversed` order to **true** only on the **first** clustering component in CQL3. 
 
 The annotation requires the value attribute to indicates the order of the current component in the key. Example:

```java
@Entity
public class MyEntity 
{
	@EmbeddedId
	private CompoundKey id;
	
	...
		
	private static class CompoundKey 
	{
		@Order(1)
		private Long userId;

		@Order(2)
		private UUID tweetId;
		...
	}
	...
}
```
<br/> 
>	Unlike Java indexes, the ordering starts at 1. It is a design choice since it is more natural for human being to start counting at 1

 For more detail on this annotation and its usage, please refer to **[Clustered Entity]**

<br/>
#### @PartitionKey

This annotation indicates which component is part of the partition key for a compound primary key.

If you have a simple partition key, this annotation is optional. By default the component having **`@Order(1)`** is considered by **Achilles** as default partition key. If you have a composite partition key with many components, add this annotation on each of them.

```java
@Entity
public class MyEntity 
{
	@EmbeddedId
	private CompoundKey id;
	
	...
		
	private static class CompoundKey 
	{
		@PartitionKey
		@Order(1)
		private Long id;

		@PartitionKey
		@Order(2)
		private String type;

		@Order(3)
		private UUID date;
		...
	}
	...
}
```
<br/> 

 In the above example, `id` and `type` are part of the composite partition key. `date` is the clustering key.

> Remark: all fields annotated with **`@PartitionKey`** should be consecutive with respect to their ordering. Failing this condition will raise an exception during **Achilles** bootstrap

<br/>
#### @Index

This annotation defines a **secondary index** on a regular column (not columns part of the PRIMARY KEY though, it will be available in Cassandra 2.0)

Additionally you can define the name of the index using the `name` attribute on the annotation.

Example

```java
@Entity
public class UserEntity {

		@Id
		private Long id;

		@Column
		@Index(name = "user_name_index")
		private String name;
				
		...
}
```

<br/>
#### @Consistency

 This annotation can be used on an entity or a **Counter** field 

 You need to specify the *read* and *write* attribute to define the corresponding consistency level.

 Example:

```java
@Entity
@Consistency(read=ConsistencyLevel.ONE,write=ConsistencyLevel.QUORUM)
public class MyBean 
{
	@Id
	private Long id;
	
	...
		
	@ConsistencyLevel(read=ConsistencyLevel.ONE,write=ConsistencyLevel.ONE)
	@Counter
	@Column
	private Long counter;

}
```
<br/>
#### @TimeUUID

This annotation tells **Achilles** to map a Java `UUID` field to **Cassandra** `timeuuid` type.

 Example:

```java
@Entity
@Consistency(read=ConsistencyLevel.ONE,write=ConsistencyLevel.QUORUM)
public class MyBean 
{
	@Id
	private Long id;
	
  @TimeUUID
  @Column 
  private UUID date;
	...
```

This is especially useful in **CQL3** to map to `timeuuid` type so you can use **[Timeuuid functions]** like `dateOf()`/`now()`/`minTimeuuid()`/`maxTimeuuid()` or `unixTimestampOf()` on native queries

<br/>
#### @EmptyCollectionIfNull

For collections and maps, **Cassandra** does not distinguish between empty collection/map and null collection/map. 

Therefore if you save an empty list, it is equivalent to setting `null` to this list, thus **deleting** it. When reading back the list, **Cassandra** will return a null value so **Achilles** will map back to a null list.

 To avoid having to check for null, you can add the **`@EmptyCollectionIfNull`** annotation on a **collection or map**, **Achilles** will then map `null` value to an empty instance of the collection/map.

> Please note that **Achilles** exposes the same behavior if the **`javax.validation.constraints.NotNull`** annotation is set on a collection/map


<br/>
#### @Strategy

Define the insert strategy on an entity. Right now only 2 values are possible: `info.archinnov.achilles.type.InsertStrategy.NOT_NULL_FIELDS` and  `info.archinnov.achilles.type.InsertStrategy.ALL_FIELDS`

 Upon call to `insert()`, depending on the chosen strategy **Achilles** will
 
 1. insert all fields on the entity, even if they are null
 2. insert only **non null** fields of the entity 

```java
@Entity
@Strategy(insert = InsertStrategy.ALL_FIELDS)
public class MyBean 
{
	@Id
	private Long id;	
	...
```
	 
Check here for more details on the **[Insert strategy]**


<br/>
#### @Enumerated

Define the encoding for enum values. This annotation applies on simple field, on value of collections and on key & value of map.
The enum exposes 2 attributes:

 1. `key`: defines the encoding for maps key. Only applies to map types
 2. `value`: defines the encoding for simple types and values of collections (list/set)
 
 
There are 2 defined encoding types: **`Encoding.NAME`** and **`Encoding.ORDINAL`**, which use respectively the enum name & ordinal
for encoding.

Example:

```java

    @Column(name = "pricing")
    @Enumerated(Encoding.ORDINAL)
    private Pricing pricing;
    
    @Column(name = "pricings")
    @Enumerated(Encoding.NAME)
    private List<Pricing> pricings;
    
    @Column(name = "pricing_per_country")
    @Enumerated(key = Encoding.ORDINAL, value = Encoding.NAME)
    private Map<Country, PricingType> pricingPerCountry;    

```   
 More details on **[Enum type]**
 
[static column]: https://github.com/doanduyhai/Achilles/wiki/Static-Columns 
[Clustered Entity]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#clustered-entity
[Timeuuid functions]: http://www.datastax.com/documentation/cql/3.0/webhelp/index.html#cql/cql_reference/cql_data_types_c.html#reference_ds_axc_xk5_yj
[Insert strategy]: https://github.com/doanduyhai/Achilles/wiki/Insert-Strategy
[Enum type]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#enum-type 
