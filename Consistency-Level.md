## Static definition

Consistency levels can be defined statically with entity mapping using the **@Consistency** annotation. Please refer to **[Achilles Custom annotations]** for more details.

<br/>
## Runtime setting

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

### On the WideMap API

 All operations on the **WideMap** API have their counterparts to support runtime consistency level:

```java

public List<KeyValue<K, V>> find(K start, K end, int count, ConsistencyLevel readLevel);
public List<KeyValue<K, V>> findBoundsExclusive(K start, K end, int count, ConsistencyLevel readLevel);
...
...

public KeyValueIterator<K, V> iterator(K start, K end, int count, ConsistencyLevel readLevel);
...

public void remove(K key, ConsistencyLevel writeLevel);
...
```

### On the Counter type

The **Counter** API exposes methods to increment and decrement value using tunable consistency level:

```java

public Long get(ConsistencyLevel readLevel);


public void incr(ConsistencyLevel writeLevel);

public void incr(Long increment, ConsistencyLevel writeLevel);


public void decr(ConsistencyLevel writeLevel);

public void decr(Long decrement, ConsistencyLevel writeLevel);

```

<br/>
### On the Counter WideMap 

 This is not possible to specify runtime consistency level on counter wide maps. **Achilles** will throw an **UnsupportedOperationException**. Runtime consistency level should be set using the **Counter** API itself.
 

<br/>
### On Batch level

It is possible to start a batch with a custom write consistency level using the **`startBatch(ConsistencyLevel readLevel,ConsistencyLevel writeLevel)`** method. Check **[Batch Mode]** for more details.

<br/>
## Settings priority

 Consistency levels can be defined at different places. Below is a summary of all type of consistency levels and their respective priority

<table border="1">
	<thead>
		<tr>
			<th>Priority</th>
			<th>Normal field</th>
			<th>WideMap type</th>
			<th>Counter type</th>
			<th>Counter WideMap type</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Lowest</td>
			<td>Default read/write consistency level defined by configuration</td>
			<td>Default read/write consistency level defined by configuration</td>
			<td>Default read/write consistency level defined by configuration</td>
			<td>Default read/write consistency level defined by configuration</td>
		</tr>
		<tr>
			<td>Lower</td>
			<td><strong>@Consistency</strong> annotation on class</td>
			<td><strong>@Consistency</strong> annotation on class</td>
			<td><strong>@Consistency</strong> annotation on class</td>
			<td><strong>@Consistency</strong> annotation on class</td>
		</tr>
		<tr>
			<td>Higher</td>
			<td>N/A</td>
			<td><strong>@Consistency</strong> annotation on field</td>
			<td><strong>@Consistency</strong> annotation on field</td>
			<td><strong>@Consistency</strong> annotation on field</td>
		</tr>
		<tr>
			<td>Highest</td>
			<td>Defined by <strong>EntityManager</strong>/by <strong>BatchMode</strong></td>
			<td>Defined by <strong>WideMap</strong> API/by <strong>BatchMode</strong></td>
			<td>Defined by <strong>Counter</strong> API/by <strong>BatchMode</strong></td>
			<td>Defined by <strong>Counter</strong> API/by <strong>BatchMode</strong></td>
		</tr>
	</body>
</table>

[Achilles Custom annotations]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Annotations
[Batch Mode]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode
