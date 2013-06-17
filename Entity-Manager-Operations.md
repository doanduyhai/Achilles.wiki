Below is a list of operations supported by **Achilles** EntityManager:

<br/>
##### `persist(Object entity)`

Persist an entity.

<br/>
##### `persist(Object entity, ConsistencyLevel writeLevel)`

Persist an entity with the given **consistency level**. All join entities with **CascadeType.PERSIST/CascadeType.ALL** will be persisted with the same consistency level

<br/>
##### `persist(Object entity, int ttl)`

Persist an entity with the given **time to live**. **This time to live only applies to the current entity**.
All join entities with **CascadeType.PERSIST/CascadeType.ALL** will be persisted normally


<br/>
##### `persist(Object entity, int ttl, ConsistencyLevel writeLevel)`

Persist an entity with the given **time to live** and **consistency level**. **This time to live only applies to the current entity**. All join entities with **CascadeType.PERSIST/CascadeType.ALL** will be persisted with the given **consistency level** but without the **time to live** 

<br/>
##### `find(Class<T> clazz,Object primaryKey)`

Find an entity by its primary key. Quite straightforward. The returned entity is in *managed* state

<br/>
##### `find(Class<T> clazz,Object primaryKey, ConsistencyLevel readLevel)`

Find an entity by its primary key using the given **consistency level**. Quite straightforward. The returned entity is in *managed* state

<br/>
#####  `T getReference(Class<T> entityClass, Object primaryKey)`

1. Create a new instance of type T
2. Assign the provided `primaryKey` to this instance
3. Return the **proxified** instance

Basically, calling `getReference()` will not hit the database thus there is **no guarantee** that the instance with `primaryKey` really exists in **Cassandra**. 

 The main use-cases for `getReference()` are:

- Update of entities for which you know the primary key and you are sure they exist. If `find()` is used
there will be an unnecessary read from **Cassandra** to load eager fields first
- Access **Counter** or **WideMap** proxy fields. In this case you don't need loading eager fields of the entities


<br/>
#####  `T getReference(Class<T> entityClass, Object primaryKey, ConsistencyLevel readLevel)`

Same as `T getReference(Class<T> entityClass, Object primaryKey)` but using the given **consistency level**.

<br/>
##### `T merge(T entity)` 

Merge the state of a *managed* entity. Flush the changes to **Cassandra** and return a new *managed* entity. The returned entity is in *managed* state.

> **Achilles** implementation of *merge()* deviates a little bit from the JPA specs. The specs say that the entity  passed as argument of *merge()* becomes detached. With **Achilles**, the entity passed as argument remains in *managed* state and is returned by the *merge()* operation.
 
Example:
```java
    User user = em.find(User.class,1L);
    user.setFirstname("DuyHai");

    User mergedUser = em.merge(user);

    // mergedUser and user are the same object
    assertTrue(mergedUser.equals(user));
```

<br/>
> **Calling `merge()` after setting a property of an entity to `null` will trigger removal of this entity from Cassandra**

<br/>
##### `T merge(T entity, ConsistencyLevel writeLevel)` 

Same as `T merge(T entity)` but using the given **consistency level**.


<br/>
##### `T merge(T entity, int ttl)` 

Same as `T merge(T entity)` but using the given **time to live**.

> Only dirty fields will be persisted with the given **time to live**. Non-dirty fields are unchanged.
The **time to live** is **not cascaded to join entities**

One common use case of this operation is to assign one particular field of an entity a ttl.

In the below example, we want to add a ttl to the `firstname` property of an user

Example:
```java
    User user = new User();
    user.setLastname("DOAN");
    user.setFirstname("DuyHai");

    user = em.merge(user);

    // Make firstname dirty by setting the same value
    user.setFirstname(user.getFirstname());

    // Apply change to firstname with ttl = 2 secs
    User mergedUser = em.merge(user,2);

    // Wait 3 secs
    Thread.sleep(3000);

    // Reload user state from Cassandra
    em.refresh(mergedUser);

    // The firstname property now is null because it has expired due to 2secs ttl
    assertTrue(mergedUser.getFirstname() == null);
```

<br/>
##### `remove(T entity)`

Remove a *managed* entity. All **WideMap** structures related to this entity are also removed. If the entity is *transient*, the methods will raise an **IllegalStateException**.


<br/>
##### `remove(T entity, ConsistencyLevel writeLevel)`

Same as `remove(T entity)` but using the given **consistency level**.


<br/>
##### `refresh(Object entity)` 

Refresh a *managed* etity. If the entity is *transient*, the methods will raise an **IllegalStateException**.
 
> Behind the scene, **Achilles** will load the entity from **Cassandra**. All *lazy* fields that have been previously loaded are cleared and will be re-loaded again upon getter invocation.


<br/>
##### `refresh(Object entity, ConsistencyLevel readLevel)` 

Same as `refresh(Object entity)` but using the given **consistency level**.

<br/>  
##### `Object getDelegate()` 

Simply return the current EntityManager instance.

<br/>
##### `void initialize(Object entity)`

This operation is **Achilles** specific. It initializes all lazy associations for the provided entity (except **WideMap/Counter** fields of course). The entity should be in *managed* mode otherwise an **IllegalStateException** will be thrown.

> **Achilles** does not recursively fetch lazy associations on join entities to avoid fetching
 all the database. If your need to initialize join entities, you should do it manually

<br/>
##### `void initialize(Collection<Object> entities)`

Same as `initialize(Object entity)` but for a collection of *managed* entities

<br/>
##### `Object unwrap(Object proxy)` 

Return the **real** object behind the proxified entity. When invoked on a **non-managed** entity, Achilles simply returns the object itself.

> Please note that all lazy fields that were not loaded in the proxy won't be available on the real
object. A common pattern is to call `initialize(proxy)` first before unproxying. Refer to **[Working with proxified entities]** for more details

<br/>
##### `Collection<Object> unwrap(Collection<Object> proxies)`

Same as `unwrap(Object proxy)` but for a collection of proxies. Retuns an **ArrayList** as collection structure

<br/>
##### `List<Object> unwrap(List<Object> proxies)` 

Same as `unwrap(Object proxy)` but for a collection of proxies. Retuns an **ArrayList**

<br/>
##### `Set<Object> unwrap(Set<Object> proxies)` 

Same as `unwrap(Object proxy)` but for a collection of proxies. Retuns a **HashSet**


[Working with proxified entities]: https://github.com/doanduyhai/Achilles/wiki/Working-with-proxified-entities