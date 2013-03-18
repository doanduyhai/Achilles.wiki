 For bean mapping, only **field-based access type** is supported by **Achilles**. Furthermore, there is no default mapping for fields. If you want a field to be mapped, you must annotate it with *@Column* or *@JoinColumn*. All fields that are not annotated by either annotationsis considered transient by **Achilles**
 
 Below is a list of all JPA annotations supported by **Achilles**.    

---------------------------------------  
##### @Entity

 Indicates that an entity is candidate for persistence. By default **Achilles** creates a column family whose name is the **class name** of the entity. If you want to specify a specific column family name, add the *@Table* annotation with the *name* attribute (see below).
 
 Example:
```java
@Entity
public class User implements Serializable
{
	private static final long serialVersionUID = 1L;
	...
	...
}
```

>	Please note that all entities must implement the `java.io.Serializable`	interface and provide a **serialVersionUID**. Failing to meet this requirement will trigger a **BeanMappingException**.
 
---------------------------------------	
##### @Table
When then *name* attribute is filled, it indicates the name of the column family used by by the **Cassandra** engine to store this entity.

 Example:

```java
@Entity
@Table(name = "users_column_family")
public class User implements Serializable
{
	private static final long serialVersionUID = 1L;
	...
	...
}
```

>	** Please note that Cassandra limits the column family name to 48 characters max.**
	
---------------------------------------	
##### @Id

 Marks a field as the primary key for the entity. The primary key can be of any type, even a plain POJO. However it must implement the `java.io.Serializable` interface otherwise an **AchillesException** will be raised.

 Under the hood, the primary key will be serialized to bytes array and  used as row key (partition key) by the **Cassandra** engine.
   
---------------------------------------
##### @Column

 Marks a field to be mapped by **Achilles**. When the *name* attribute of *@Column* is given, the field
 will be mapped to this name. Otherwise the field name will be used.

 Example:

```java
@Column(name = "age_in_years")
private Long age; 
```

 When put on a **WideMap** field, the *table* attribute of *@Column* annotation indicates the external column family to be used for the wide map. For more details, check [External WideMap][externalWideMap]

 Example:

```java
@Column(table="my_tweets_column_family")
private WideMap<UUID,Tweet> tweets;
```

---------------------------------------	
##### @OneToOne, @ManyToOne, @OneToMany, @ManyToMany

 These annotations should be used only along with *@JoinColumn*.
 
Example:

```java
@Table
public class Tweet implements Serializable
{
	private static final long serialVersionUID = 1L;

	@Id
	private UUID id;

	@ManyToOne
	@JoinColumn
	private User creator;
		
	...
	...
}	
```
	
 Another example: 

```java
@Table
public class User implements Serializable
{
	private static final long serialVersionUID = 1L;

	@Id
	private Long id;

	...

	@ManyToMany(cascade = CascadeType.ALL)
	@JoinColumn
	private WideMap<Integer, Tweet> timeline;

	...
}	
```

 Suppported JPA cascade styles are:
 
 * ALL
 * PERSIST
 * MERGE
 * REFRESH 

 *CascadeType.REMOVE* is not supported by **Achilles** as per design (check [Join columns][joinColumns] for more details) 

 *CascadeType.RESFRESH* is implicit for join columns. 

 *CascadeType.ALL* in **Achilles** is just a shortcut for `{CascadeType.PERSIST,CascadeType.MERGE}`
   
---------------------------------------	
##### @JoinColumn	

 Marks a field to be mapped by **Achilles**. When the *name* attribute of *@JoinColumn* is given, the field
 will be mapped to this name. Otherwise the field name will be used.
 
 For a join column, only the primary key of the join entity is persisted by the **Cassandra** storage engine. **Achilles** will take care of loading the join entity at runtime in the background. For more details, check [Join columns][joinColumns]
 
 **By definition, all join columns are lazy**
 
 Example:

```java
@ManyToMany(cascade = CascadeType.ALL)
@JoinColumn(table="timeline_column_family")
private WideMap<UUID,Tweet> timeline;
```


## Specific Achilles Annotations	

##### @ColumnFamily

 The *@ColumnFamily* custom annotation should be put on an entity, along with the JPA *@Entity* annotation. 
 
 Example is better than words:
```java
@Entity
@ColumnFamily
@Table("good_old_column_family")
public class ColumnFamilyEntity implements Serializable
{
	private static final long serialVersionUID = 1L;

	@Id
	private Long id;

	@Column
	private WideMap<Integer, String> wideMap;
} 
```
 For more details, please report to the [Direct Column Family Mapping][cfDirectMapping] page.

---------------------------------------	 
##### @Lazy

 When put on a *@Column* field, this annotation makes it lazy. When the entity is loaded by **Achilles**, only eager fields are loaded. Lazy fields will be loaded at runtime when the getter is invoked.

 By design, all **WideMap** fields are lazy.
 
 A *lazy* Collection or Map field will be loaded entirely when the getter is invoked.
 
 It does not make sense to put a *@Lazy* annotation on a *@JoinColumn* since the latter is lazy by definition. However doing so will not raise error, it will be silently ignored by **Achilles**

---------------------------------------	 
##### @Key

 This annotation is used to define multi component column keys. It should be used in a class which extends the **MultiKey** interface.
 
 The annotation exposes one mandatory *order* attribute to indicates the order of the current component in the key.

<br/> 
>	Unlike Java indexes, the ordering for @Key start at 1. It is a design choice since it is more natural for human being to start counting at 1

<br/>

 For more detail on this annotation and its usage, please refer to  [Multi components Keys][multiComponentKeys]

---------------------------------------	 
##### @Counter

 This annotation should be used on a simple field of type `java.lang.Long` or **long** primitive type. 
 It can also be used on a **WideMap** field of value type `java.lang.Long` or **long**. 
 
 Example:

```java
@Counter
@Column
private long version;

@Counter
@Column
WideMap<String,Long> itemsClickNb; 
```

 Refer to [Counters][counters] for more details
 
---------------------------------------	 
##### @Consistency

 This annotation can be used on an entity, an external **WideMap** field, a counter field or an externa
 **WideMap** counter field. 

 You need to specify the *read* and *write* attribute to define the corresponding consistency level.

 Example:

```java
@Entity
@Consistency(read=ConsistencyLevel.ONE,write=ConsistencyLevel.ALL)
public class MyBean implements Serializable
{
	@Id
	private Long id;
	
	...
	
	@ConsistencyLevel(read=ConsistencyLevel.ONE,write=ConsistencyLevel.ONE)
	@Column(table="external_column_family")
	private WideMap<Integer,String> wideMap;

	...

	@ConsistencyLevel(read=ConsistencyLevel.ONE,write=ConsistencyLevel.ONE)
	@Counter
	@Column
	private Long counter;

}
```

 For more details, please refer to [Consistency Level][cl]

[externalWideMap]: https://github.com/doanduyhai/Achilles/wiki/External-WideMap
[joinColumns]: https://github.com/doanduyhai/Achilles/wiki/Join-Columns
[cfDirectMapping]: https://github.com/doanduyhai/Achilles/wiki/Direct-Column-Family-Mapping
[multiComponentKeys]: https://github.com/doanduyhai/Achilles/wiki/Multi-Components-Keys
[counters]: https://github.com/doanduyhai/Achilles/wiki/Counters
[cl]: https://github.com/doanduyhai/Achilles/wiki/Consistency-Level