## Definition

 Sometimes you don't want to use entities to persist data but just plain old **Cassandra** column families. In this case **WideRow** is best choice for you.

 Basically a **WideRow** is an **Achilles** entity:

* annotated with **@WideRow**
* has an **@Id** field representing the **Cassandra** row key (partition key)
* has a **WideMap** field to access the underlying **Cassandra** column family structure

<br/>
## WideRow Operations 

 The only way to work directly with **Cassandra** wide row in **Achilles** is to use a **WideMap** proxy and the only way to obtain such a proxy is to get it through a _managed_ entity.

 With this perspective, a **WideRow** is just a wrapper entity to let you interact with the **WideMap** structure.

 Below is the JPA operations available for a **WideRow**

* find : return a _managed_ entity without hitting the database.
* merge : throw an **AchillesException**
* refresh : throw an **AchillesException**
* remove : remove the related **WideMap** structure

As you can notice, only the `find()` and `remove()` operations are useful. The others one are just not relevant for a **WideRow** (there is nothing to `merge` or `refresh` since a wide row is not really a JPA entity).

 To initialize a **WideRow**, you invoke `find()` on the EntityManager passing the target class and primary key as parameter. **Achilles** will create and return a _managed_ wide row entity on which you can get the **WideMap** field and do some slice queries

 To remove an entire row in the underlying **Cassandra** column family, you just need to invoke `remove`
on the _managed_ wide row entity.

<br/>
## Usage

```java
@Entity
@WideRow
@Table(name="user_tweets")
public class TweetWideRow implements Serializable {
	
	private static final long serialVersionUID = 1L;

	@Id
	private Long userId;

	@Column
	private WideMap<UUID,String> userTweets;

	...
}

// Initialize the WideRow entity with userId
TweetWideRowEntity wideRow = em.find(TweetWideRowEntity.class,11L);

WideMap<UUID,String> userTweets = wideRow.getUserTweets();

// Insert 2 new tweets for user with id 11
userTweets.insert(uuid1,"tweet 1");
userTweets.insert(uuid2,"tweet 2");
```
 In the above example, we initialize the wide row with the primary key 11L, which corresponds indeed to the userId.

 Next we access the **WideMap** field and insert 2 tweets for the user.

 Under the hood, 2 insert requests will be sent to **Cassandra**:

* column family: "**user_tweets**"
* row key : **11L**
* column names : **{uuid1,uuid2}**
* values : **{"tweet 1","tweet 2"}**


