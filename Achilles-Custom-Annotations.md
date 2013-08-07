### @Lazy

 When put on a **@Column** field, this annotation makes it lazy. When an entity is loaded by **Achilles**, only eager fields are loaded. Lazy fields will be loaded at runtime when the getter is invoked.

  
 A *lazy* Collection or Map field will be loaded entirely when the getter is invoked.
 
 It does not make sense to put a **@Lazy** annotation on a **@JoinColumn** since the latter is lazy by definition. However doing so will not raise error, it will be silently ignored by **Achilles**

<br/>
### @Order

 This annotation is used to define components for compound primary keys. It should be used in a class which is an `@EmbeddedId` for an entity.
 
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

<br/>

 For more detail on this annotation and its usage, please refer to **[Clustered Entity]**

<br/>
### @Consistency

 This annotation can be used on an entity or a **Counter** field 

 You need to specify the *read* and *write* attribute to define the corresponding consistency level.

 Example:

```java
@Entity
@Consistency(read=ConsistencyLevel.ONE,write=ConsistencyLevel.ALL)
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
