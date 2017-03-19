## Static definition

Consistency levels can be defined statically with entity mapping using the **`@Consistency`** annotation. 
Please refer to **[Achilles Annotations]** for more details.

<br/>

## Runtime setting

For all the **[CRUD API]** and **[DSL API]**, **Achilles** allow you to inject Consistency level:

```java

	manager
		.crud() | .dsl() 
		...
		.withConsistencyLevel(...)
		.execute() | getOne() | getList() ...
		
```

<br/>

## Settings priority

 Consistency levels can be defined at different places. Below is a summary of all type of consistency levels and 
 their respective priority

<table border="1">
	<thead>
		<tr>
			<th>Priority (in ascending order). </th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>0</td>
			<td>Hard-coded defaults <strong>LOCAL_ONE</strong> and <strong>LOCAL_SERIAL</strong></td>
		</tr>	
		<tr>
			<td>1</td>
			<td>Default consistency level defined on the <em>com.datastax.driver.core.Cluster</em> object</td>
		</tr>
		<tr>
			<td>2</td>
			<td>Default consistency level defined in <strong>Achilles</strong> configuration (if any)</td>
		</tr>
		<tr>
			<td>3</td>
			<td>Default read/write/serial <strong>consistency level map</strong> defined in <strong>Achilles</strong> configuration (if any)</td>
		</tr>
		<tr>
			<td>4</td>
			<td>Static <strong>@Consistency</strong> annotation on class</td>
		</tr>
		<tr>
			<td>5</td>
			<td>Defined at runtime using <em>withConsistency(...)</em> method</td>
		</tr>
	</body>
</table>

[CRUD API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#crud
[DSL API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#dsl
[Achilles Annotations]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Annotations

