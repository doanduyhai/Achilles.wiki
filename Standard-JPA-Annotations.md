 For bean mapping, only **field-based access type** is supported by **Achilles**. Furthermore, there is no default mapping for fields. If you want a field to be mapped, you must annotate it with *@Column* or *@JoinColumn*. All fields that are not annotated by either annotations are considered transient by **Achilles**
 
 Below is a list of all JPA annotations supported by **Achilles**.    


***
 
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

>	Please note that all entities must implement the `java.io.Serializable`	interface and provide a **serialVersionUID**. Failing to meet this requirement will trigger a **AchillesBeanMappingException**.
 
***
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
 A class annotated either by @Entity or by @Table annotation is an entity candidate for **Achilles**. Thus the @Entity annotation is not strictly required. This constraint relaxing is necessary because when using **Achilles** along-side with a JPA implementation like Hibernate, you don't want it to detect your **Achilles** entity as a JPA entity.
 
<br/>
>	** Please note that Cassandra limits the column family name to 48 characters max.**
	
***
##### @Id

 Marks a field as the primary key for the entity. The primary key can be of any type, even a plain POJO. However it must implement the `java.io.Serializable` interface otherwise an **AchillesBeanMappingException** will be raised.

 Under the hood, the primary key will be serialized to bytes array and  used as row key (partition key) by the **Cassandra** engine.
   
***
##### @Column

 Marks a field to be mapped by **Achilles**. When the *name* attribute of *@Column* is given, the field
 will be mapped to this name. Otherwise the field name will be used.

 Example:

```java
@Column(name = "age_in_years")
private Long age; 
```

 When put on a **WideMap** field, the *table* attribute of *@Column* annotation indicates the name of the column family to be used for the wide map. For more details, please read the WideMap API chapter.

 The *table* attribute is mandatory for **WideMap** field. Missing *table* attribute will trigger an **AchillesBeanMappingException**.

 Example:

```java
@Column(table="my_tweets_column_family")
private WideMap<UUID,Tweet> tweets;
```
***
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
	@JoinColumn(table="timeline")
	private WideMap<Integer, Tweet> timeline;

	...
}	
```

 Suppported JPA cascade styles are:
 
 * ALL
 * PERSIST
 * MERGE
 * REFRESH 

 *CascadeType.REMOVE* is not supported by **Achilles** as per design (check **[Cascading styles]** for more details) 

 *CascadeType.RESFRESH* is implicit for join columns. 

 *CascadeType.ALL* in **Achilles** is just a shortcut for `{CascadeType.PERSIST,CascadeType.MERGE}`

> Please note that **Achilles** does not verify the semantic of @OneToOne, @OneToMany, @ManyToOne and @ManyToMany annotations. For instance you can set the  @ManyToMany annotation on a non-collection type. **Achilles** only use the cascade type of these annotations.
<br/>  

***
##### @JoinColumn	

 Marks a field to be mapped by **Achilles**. When the *name* attribute of *@JoinColumn* is given, the field
 will be mapped to this name. Otherwise the field name will be used.
 
 For a join column, only the primary key of the join entity is persisted by the **Cassandra** storage engine. **Achilles** will take care of loading the join entity at runtime in the background. For more details, check **[Join Columns]**
 
 **By definition, all join columns are lazy**
 
 Example:

```java
@ManyToMany(cascade = CascadeType.ALL)
@JoinColumn(table="timeline_column_family")
private WideMap<UUID,Tweet> timeline;
```

[Join Columns]: https://github.com/doanduyhai/Achilles/wiki/Join-Columns-&-Cascading
[Cascading styles]: https://github.com/doanduyhai/Achilles/wiki/Join-Columns-&-Cascading#cascading-styles