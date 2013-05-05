## Static definition

Consistency levels can be defined statically with entity mapping using the **@Consistency** annotation. Please refer to [Achilles Custom annotations] for more details.

<br/>
## Runtime consistency level

### On the EntityManager

For each JPA operations on the EntityManager, **Achilles** extends it to support tunable consistency level at runtime:

```java
public <T> T find(Class<T> entityClass, Object primaryKey, ConsistencyLevel readLevel);

public <T> T getReference(Class<T> entityClass, Object primaryKey, ConsistencyLevel readLevel);

public void persist(Object entity, ConsistencyLevel writeLevel);

public <T> T merge(T entity, ConsistencyLevel writeLevel);

public void refresh(Object entity, ConsistencyLevel readLevel);

public void remove(Object entity, ConsistencyLevel writeLevel);
```


