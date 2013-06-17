## Rationale 

 Most of NoSQL technologies recommend denormalizing (duplicating) data to improve performances but there are use cases where you cannot duplicate data, for example with *shared* entities.

 When an entity is *shared*, it can be accessed by many other entities and its state modified. If this *shared* entity content is duplicated, you must manage the state by tracking all copies of the entity to apply changes, a real nightmare.

 For such use cases, it is totally relevant to keep just one copy of the entity and only share its *id*. That's how join columns work in SQL. Of course this design choice is costly since each read operation on a join column will result in 2 read requests to **Cassandra**, one to fetch the primary key and another the fetch the join entity.

 In the background, **Achilles** persists only the primary key of the join entity and will use it to fetch the entity when the getter of the field is invoked, it's a pretty standard design.

>  The join feature has been designed so address some specific use cases where denormalizing is not possible or is too cumbersome to manage. **For the sake of performance it is highly recommended not to abuse join columns**

<br/>
## Cascading styles

 There are 5 types of cascading styles defined by JPA:

* PERSIST
* MERGE
* REFRESH
* REMOVE
* ALL, which is just a shortcut for all the 4 types

Out of the above 4 types, **Achilles** only support the first 3 {PERSIST, MERGE, REFRESH} and the ALL type. 

> The reason for not supporting cascade REMOVE is that unlike relational databases, there is no integrity check in **Cassandra** for join values so removing an entity can produce unexpected behaviors if it is referenced somewhere else. This restriction may be lift in future if a consistent behavior can be found when dealing with references to *non-existing* entities.

This being said, **orphanRemoval** attribute on *@OneToMany* and *@OneToOne* annotations is ignored by **Achilles**.

 CascadeType.REFRESH is supported but is optional because internally **Achilles** always reloads (lazily) the join entity when the enclosing entity is refreshed.

<br/>
## Cascading algorithm

#### With simple join entity

* On `entityManager.persist()` invocation:
    * If the _CascadeType.PERSIST_ or _CascadeType.ALL_ has been configured, **Achilles** will save the join entity, cascade persist the join entity, **merging (and not replacing)** its state with any existing state in **Cassandra**. 
    * Else
        * If the configuration parameter _achilles.consistency.join.check_ is set to `true` **Achilles** will check for the existence of the join entity by loading it. If it cannot be found, an **AchillesException** is raised
        * Else **Achilles** performs no integrity check
<br/><br/>
* On `entityManager.merge()` invocation:

    * If the _CascadeType.MERGE_ or _CascadeType.ALL_ has been configured:
        * If the join entity is not *managed*, **Achilless** will simply persist it and save its primary key in the enclosing entity
    * Else just invoke `entityManager.merge()` on the join entity. All the dirty check mechanism will be applied as usual.
        * If the configuration parameter _achilles.consistency.join.check_ is set to `true` **Achilles** will check for the existence of the join entity by loading it. If it cannot be found, an **AchillesException** is raised
        * Else **Achilles** performs no integrity check
  
* On `entityManager.refresh()` invocation: nothing happens, the join entity will be reloaded automatically on the next invocation of getter method. Indeed the _CascadeType.REFRESH_ is not really useful 
 
* On `entityManager.remove()` action: nothing happens because _CascadeType.REMOVE_ is not supported by design

* **On getter invocation, if Achilles cannot find any joined entity with the primary key, a `null` value is returned**

##### With **WideMap** join entity 
 
 1. On _put(K key, V value)_ method invocation: similar behavior as `entityManager.persist()`
   
 2. On _findxxx()_, _get()_ or _.terator()_  methods invocation: **Achilles** is just loading the joined entity using its primary key. **If the entity does not exists, Achilles return `null`**

<br/>
## Join columns in action

 Let's consider the Twitter example. We define below **Tweet** and **User** entities:
```java
@Entity
public class Tweet implements Serializable
{
	private static final long serialVersionUID = 1L;

	@Id
	private UUID id;

	@ManyToOne
	@JoinColumn
	private User creator;

	@Column
	private String content;
}


@Entity
public class User implements Serializable
{
	private static final long serialVersionUID = 1L;

	@Id
	private Long id;

	@Column
	private String firstname;

	@Column
	private String lastname;

	@OneToMany(cascade = CascadeType.ALL)
	@JoinColumn(table = "tweet_line")
	private WideMap<UUID, Tweet> tweetline;

	@ManyToMany
	@JoinColumn(table = "timeline_column_family")
	private WideMap<UUID, Tweet> timeline;

	@ManyToMany(cascade = CascadeType.REFRESH)
	@JoinColumn(table = "friends")
	private WideMap<Long, User> friends;

	@ManyToMany(cascade = CascadeType.REFRESH)
	@JoinColumn(table = "followers")
	private WideMap<Long, User> followers;
}
```

 The **Tweet** class becomes an entity managed by **Achilles** instead of POJO. It has a join column *author* pointing to the **User** entity. There is no cascading set on this relationship because persisting or merging a **Tweet** should not modify the author **User** instance.

 The **User** entity has 
 
 1. a join **WideMap** _tweets_ field which keeps the primary key of each **Tweet**. **Achilles** will load the whole entity when the _tweets_ element is accessed (invocation of *find()*, *get()* or *iterator()* ). _CascadeType.**ALL**_ has been set on this field because we want **Achilles** to persist effectively the **Tweet** when adding it to the user tweetline.

   
 2. a join **WideMap** _timeline_ field which keeps track of all tweets in the user timeline. There is no need to cascade persist on this field  since the tweet in an user timeline has been persisted already when the author saved it in its own *tweetline* (see point 1. above)

   
 3. a join **WideMap** called _friends_ which indexes all the friends of current user by their id. _CascadeType.**REFRESH**_ is set but not mandatory because join entities will be loaded from **Cassandra** anyway when accessed.
   
 4. similarly, an join **WideMap** for all user' _followers_
<br/>
 
In this example we use join columns for *friends* and *followers* fields because we want to load the up-to-date **User** entity. Persisting a copy of each user as plain POJO is not an option since the **User** entity state (firstname/lastname) can change over time.

<br/>
## Join entities relationship

Unlike ORMs _à la_ Hibernate, **Achilles** does not manage relationship between join entities. There is no check on the semantics of **@OneToOne/@OneToMany/@ManyToOne/@MantyToMany** annotations.

 For example, the following mapping is perfectly valid with **Achilles**:

```java

@OneToOne
@JoinColumn
List<User> friends;
```

 With Hibernate, the `friends` property only supports **@OneToMany** or **@ManyToMany** annotations.
 
 This being said, since relationships between join entities are not managed, you have to take care of them yourself manually in the code. **Achilles** does not detect the _owner side_ of relationship for you.

Example:

```java

User father = new User();
User child = new User();

// Associate child to its father
father.getChildren().add(child);

// Set the father for the child
child.setFather(father);


em.persist(father);  // or em.persist(child);
```

 In the above example, the father-child relationship is managed manually