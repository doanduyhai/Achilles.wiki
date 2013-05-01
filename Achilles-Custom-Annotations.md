##### @ColumnFamily

 The *@ColumnFamily* custom annotation should be put on an entity, along with the JPA *@Entity* or *@Table* annotation. 
 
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

***	 
##### @Lazy

 When put on a *@Column* field, this annotation makes it lazy. When an entity is loaded by **Achilles**, only eager fields are loaded. Lazy fields will be loaded at runtime when the getter is invoked.

 By design, all **WideMap** fields are lazy.
 
 A *lazy* Collection or Map field will be loaded entirely when the getter is invoked.
 
 It does not make sense to put a *@Lazy* annotation on a *@JoinColumn* since the latter is lazy by definition. However doing so will not raise error, it will be silently ignored by **Achilles**

***	 
##### @Key

 This annotation is used to define multi component column keys. It should be used in a class which extends the **MultiKey** interface.
 
 The annotation exposes one mandatory *order* attribute to indicates the order of the current component in the key.

<br/> 
>	Unlike Java indexes, the ordering for @Key start at 1. It is a design choice since it is more natural for human being to start counting at 1

<br/>

 For more detail on this annotation and its usage, please refer to  [Multi components Keys][multiComponentKeys]

***
##### @Consistency

 This annotation can be used on an entity, a **WideMap** field, a **Counter** field or a 
 **CounterWideMap** field. 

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