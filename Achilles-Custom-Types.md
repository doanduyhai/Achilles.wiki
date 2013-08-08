To support all **Cassandra** specific but powerfull features such as tunable consistency levels or counters, **Achilles** introduces custom Java types:

<br/>
#### ConsistencyLevel
It is an enum exposing all existing consistency levels in Cassandra:

* ANY
* ONE
* TWO
* THREE
* QUORUM
* EACH_QUORUM
* LOCAL_QUORUM
* ALL

Because **Achilles** supports both **CQL** & **Thrift** implementations, it has to define a custom enum for Consistency instead of re-using the enums provided by **Hector** or **Java Driver Core** libraries.
 
 See **[Consistency Level]** for more details

<br/>
#### Counter
This type represents a **Cassandra** counter column. It exposes the following methods:

```java
	public Long get();

	public Long get(ConsistencyLevel readLevel);

	public void incr();

	public void incr(ConsistencyLevel writeLevel);

	public void incr(Long increment);

	public void incr(Long increment, ConsistencyLevel writeLevel);

	public void decr();

	public void decr(ConsistencyLevel writeLevel);

	public void decr(Long decrement);

	public void decr(Long decrement, ConsistencyLevel writeLevel);
```

 For more details on counters, see **[Counter type]**

<br/>
#### CounterBuilder

 The above `Counter` type can be gotten only from a 'managed' entity. If you want to persist a transient entity having counter fields, you should use the `CounterBuilder` type provided by **Achilles**

 The builder exposes the following static methods:

```java
    public static Counter incr() 

    public static Counter incr(Long incr) 

    public static Counter decr() 

    public static Counter decr(Long decr) 
```

 The only sensible usage for `CounterBuilder` is for transient entity persistence. Example:

```java
@Entity
public class UserEntity
{
    @Id
    private Long userId;

    @Column
    private Counter 

    private UserEntity(Long userId,.....,Counter popularity)
    {
        this.userId = userId;
        ...
        this.popularity = popularity;
    }
    ...
}

 // Creating a new user with initial popularity value set to 100
 em.persist(new UserEntity(10L,....,CounterBuilder.incr(100L));
```

[Consistency Level]: https://github.com/doanduyhai/Achilles/wiki/Consistency-Level
[Counter type]:https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#counter-type