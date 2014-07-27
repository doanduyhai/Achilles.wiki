## Static definition

Consistency levels can be defined statically with entity mapping using the **`@Consistency`** annotation. Please refer to **[Achilles Annotations]** for more details.

<br/>
## Runtime setting

### On PersistenceManager

For each operations on the PersistenceManager, **Achilles** extends it to support options at runtime:

```java
public <T> T find(Class<T> entityClass, Object primaryKey, Options options);

public <T> T getProxy(Class<T> entityClass, Object primaryKey, Options options);

public <T> T insert(T entity, Options options);

public <T> T insertOrUpdate(T entity, Options options);

public void update(T entity, Options options);

public void refresh(Object entity, Options options);

public void remove(Object entity, Options options);
```

 For more details, please refer to **[Options]**

<br/>

### On Batch level

It is possible to start a batch with a custom write consistency level using the **`startBatch(ConsistencyLevel consistencyLevel)`** method. Check **[Batch Mode]** for more details.

<br/>
## Settings priority

 Consistency levels can be defined at different places. Below is a summary of all type of consistency levels and their respective priority

<table border="1">
	<thead>
		<tr>
			<th>Priority</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Lowest</td>
			<td>Default read/write consistency level defined by configuration</td>
		</tr>
		<tr>
			<td>Lower</td>
			<td><strong>@Consistency</strong> annotation on class</td>
		</tr>
		<tr>
			<td>Normal</td>
			<td><strong>@Consistency</strong> annotation on field for <strong>Counter</strong> type</td>
		</tr>
		<tr>
			<td>Higher</td>
			<td>Defined by <strong>PersistenceManager</strong>/by <strong>BatchMode</strong></td>
		</tr>
	</body>
</table>

[Options]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#options
[Achilles Annotations]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Annotations
[Batch Mode]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode
