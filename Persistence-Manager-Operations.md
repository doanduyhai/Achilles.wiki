Below is a list of operations supported by **Achilles** `PersistenceManager`:

### Insert transient entity
`<T> T insert(T entity)` : insert a transient entity and return a proxified entity.

`<T> T insert(T entity, Options options)` : insert an entity with the given **options**. More details on **[Options]**


Using InsertStrategy.ALL_FIELDS, if you insert twice two instances of the same entity class and same primary key, all previous values will be removed or replaced by new ones

Example is better than words

```java
@Entity 
public class UserEntity 
{
    //Default constructor
    public UserEntity() {}
    
    //First constructor with login
    public UserEntity(Long userId,String login)
    {
        ...
    }

    //Second constructor more comprehensive
    public UserEntity(Long userId,String login,String firstname,String lastname,Long age)
    {
        ...
    }
}    

manager.insert(new UserEntity(10L,"jdoe","John","Doe",32));
manager.insert(new UserEntity(10L,"pnewton"));
```

 After the second `manager.insert()`, the `UserEntity` table will contain only 2 values : `userId` and `login`. Setting a value to **null** is equivalent to removing the corresponding column in Cassandra.
In the table, we'll have:
 
```sql
SELECT * FROM userentity WHERE userid = 10;

 userid | login    | firstname | lastname | age
--------+----------+-----------+----------+-----
 10     | pnewton  | null      | null     | null
``` 

If we were using **`InsertStrategy.NOT_NULL_FIELDS`**, after the 2<sup>nd</sup> insert we'll have:

```sql
SELECT * FROM userentity WHERE userid = 10;

 userid | login    | firstname | lastname | age
--------+----------+-----------+----------+-----
 10     | pnewton  | John      | DOE      | 32l
```  

See **[Insert Strategy]** for more details

<br/>

### Update for modifications
`update(Object entity)`: update the state of a *managed* entity. Flush the changes to **Cassandra** 

Example:

```java
    User user = manager.find(User.class,1L);
    user.setFirstname("DuyHai");

    manager.update(user);
```

<br/>

> **Calling `update()` after setting a property of an entity to `null` will trigger removal of this entity from Cassandra**

<br/>
`update(Object entity, Options options)`: same as _update(Object entity)_ but using the given **options**. More details on **[Options]**

One common use case of this operation is to assign one particular field of an entity a TTL or timestamp.

In the below example, we want to add a TTL to the `firstname` property of an user

Example:

```java
    User user = new User();
    user.setId(10L);
    user.setLastname("DOAN");
    user.setFirstname("DuyHai");

    User managedUser = manager.insert(user);

    // Make firstname dirty by setting the same value
    managedUser.setFirstname(managedUser.getFirstname());

    // Apply change to firstname with ttl = 2 secs
   manager.update(managedUser,OptionsBuilder.withTtl(2));

    // Wait 3 secs
    Thread.sleep(3000);

    // Reload user state from Cassandra
    manager.refresh(managedUser);

    // The firstname property now is null because it has expired due to 2secs ttl
    assertTrue(managedUser.getFirstname() == null);
```

<br/>
### Direct Update (without prior reading from Cassandra)

`T forUpdate(Class<T> entityClass, Object primaryKey)`: 

1. Create a new instance of type T
2. Assign the provided `primaryKey` to this instance
3. Return the **proxified** instance

Basically, calling `forUpdate()` will not hit the database thus there is **no guarantee** that the instance with `primaryKey` really exists in **Cassandra**. 

 The main use-cases for `forUpdate()` are:

- Update of entities for which you know the primary key and you are sure they exist. If `find()` is used there will be an unnecessary read from **Cassandra** to load the entity first
- Access **Counter** proxy fields. In this case you don't need loading the entity at all

Example:

```java

    User proxy = manager.forUpdate(User.class,10L);
    
    proxy.setAge(33);
    
    manager.update(proxy); //Will generate an UPDATE statement
```

For more details, please check **[Direct Update Proxy]**

<br/>
### Insert or update

 To save you the hassle to switch beetween the `insert()` and `update()` operations, you can use `insertOrUpdate()`.
 This method is just a shortcut and will call
 <ul>
    <li>`insert()` if the passed entity is transient</li>
    <li>`update()` if the passed entity is in _managed_ state</li>
 </ul>

<br/>

### Deleting entities
`delete(T entity)`: delete a *managed* entity. All counters values related to this entity are also deleted. If the entity is *transient*, the methods will raise an **IllegalStateException**.

`delete(T entity, Options options)`: same as _delete(T entity)_ but using the given **options**. Only Consistency level is used. TTL and timestamp values are ignored if set. More details on **[Options]**

<br/>
<br/>
`deleteById(T entity, Object primaryKey)`: delete an entity by its primary key. This method proves to be quite convenient because you need not load the entity before deleting it as with `delete()`

`deleteById(T entity, Object primaryKey, Options options)`: same as _deleteById(T entity,Object primaryKey)_ but using the given **options**.

<br/>

### Find entities

`find(Class<T> clazz,Object primaryKey)`: find an entity by its primary key. Quite straightforward. The returned entity is in *managed* state

`find(Class<T> clazz,Object primaryKey, Options options)`: find an entity by its primary key using the given **options**. Only Consistency level is used. All other values are ignored if set. More details on **[Options]**

### Refreshing managed entities
`refresh(Object entity)`: refresh a *managed* etity. If the entity is *transient*, the methods will raise an **IllegalStateException**.
 
> Behind the scene, **Achilles** will reload the entity from **Cassandra**. 


<br/>
`refresh(Object entity, Options options)`: same as _refresh(Object entity)_ but using the given **options**.

<br/>

### Initialization and proxy removal
 The following methods are useful for dealing with proxified entities

<br/>
`void initialize(Object entity)`: this operation is **Achilles** specific. It initializes all counter fields for the provided entity because they are lazily loaded. The entity should be in *managed* mode otherwise an **IllegalStateException** will be thrown.

<br/>
`void initialize(List<Object> entities)`: same as _initialize(Object entity)_ but for a list of *managed* entities

`void initialize(Set<Object> entities)`: same as _initialize(Object entity)_ but for a set of *managed* entities

`Object removeProxy(Object proxy)`: return the **real** object behind the proxified entity. When invoked on a **non-managed** entity, Achilles simply returns the object itself.

> Please note that all counter fields that were not loaded in the proxy won't be available on the real
object. A common pattern is to call `initialize(proxy)` first before removing proxy. Refer to **[Working with proxified entities]** for more details

<br/>
`List<Object> removeProxy(Collection<Object> proxies)`: same as _removeProxy(Object proxy)_ but for a list of proxies. Retuns an `ArrayList` instance

`Set<Object> removeProxy(Set<Object> proxies)`: same as _removeProxy(Object proxy)_ but for a set of proxies. Retuns a `HashSet` instance

`T initAndRemoveProxy(T entity)`: short-hand for _initialize(entity)_ followed by _removeProxy(entity)_

`List<T> initAndRemoveProxy(List<T> entity)`: same as _T initAndRemoveProxy(T entity)_ but for a `List`

`Set<T> initAndRemoveProxy(Set<T> entity)`: same as _T initAndRemoveProxy(T entity)_ but for a `Set`

<br/>

### Misc
`Session getNativeSession()`: return the underlying Java Driver core Session object

`Object serialiseToJSON(Object entity)`: serialize to JSON an entity using the pre-configured or default `Object Mapper`

`<T> T deserializeFromJSON(Class<T> type, String serialized)`: deserialize an object from JSON using the pre-configured or default `Object Mapper`

`@PreDestroy shutDown()`: sends a shutdown signal to the internal Thread pool to clean up resources.

[Insert Strategy]: https://github.com/doanduyhai/Achilles/wiki/Insert-Strategy 
[Options]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#options
[Working with proxified entities]: https://github.com/doanduyhai/Achilles/wiki/Working-with-proxified-entities
[Direct Update Proxy]: https://github.com/doanduyhai/Achilles/wiki/Direct-Update-Proxy