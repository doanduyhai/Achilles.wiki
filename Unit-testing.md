### Test Resources

For TDD lovers, **Achilles** comes along with a **JUnit** rule to start an embedded Cassandra server in memory and bootstrap the framework.

 The rule extends JUnit `ExternalResource` and exposes the following methods:

```java
public class AchillesCQLResource
{
	public Session getNativeSession();

	public CQLPersistenceManagerFactory getPersistenceManagerFactory();

	public CQLPersistenceManager getPersistenceManager();
} 

public class AchillesThriftResource
{
	public Cluster getCluster();

	public Keyspace getKeyspace();

	public ThriftPersistenceManagerFactory getPersistenceManagerFactory();

	public ThriftPersistenceManager getPersistenceManager();
}
```

As exposed above, there is one test resource for each implementation (CQL3/Thrift). 

To obtain a resource, you should use the dedicated builder:
`AchillesCQLResourceBuilder` or `AchillesThriftResourceBuilder`. The builders exposes the following methods



1. `withEntityPackage(entityPackages)`: provide a list of packages, separated by comma, for entity discovery.
    Example: `com.myproject.entity,com.myproject.core.entity`

2. `noEntityPackages()`: for **CQL3** only. It is not mandatory for **CQL3** implementation. You can bootstrap **Achilles** without any mapped entity and use it as a plain data mapper for your native CQL3 queries

3. `tablesToTruncate(String...tables)`: list all tables to be truncated before or/and after each test

4. `truncateBeforeTest()`: self-explanatory

5. `truncateAfterTest()`: self-explanatory

6. `truncateBeforeAndAfterTest()`: self-explanatory. **DEFAULT** value

<br/>
### Usage 

 Below is a sample code to demonstrate how to use **Achilles** rules
```java
public class MyTest
{

	@Rule
	public AchillesCQLResource resource = AchillesCQLResourceBuilder.withEntityPackages
	("com.project.entity").tablesToTruncate("table1","anotherTable").build();

	private CQLPersistenceManager manager = resource.getPersistenceManager();

	@Test
	public void should_test_something() throws Exception
	{
		...
		manager.persist(myEntity);
		...
	}
}
```

 In the log file, if the logger `ACHILLES_DML_STATEMENT` is activated, we can see:

<pre>
DEBUG ACHILLES_DML_STATEMENT@:truncateTable Simple query : [TRUNCATE table1] with CONSISTENCY LEVEL [ALL] 

DEBUG ACHILLES_DML_STATEMENT@:logDMLStatement Prepared statement : [INSERT INTO table1(id,age_in_years,name,label,preferences) VALUES (?,?,?,?,?);] with CONSISTENCY LEVEL [ONE] 
DEBUG ACHILLES_DML_STATEMENT@:logDMLStatement Prepared statement : [UPDATE achilles_counter_table SET counter_value = counter_value + ? WHERE fqcn = ? AND primary_key = ? AND property_name = ?] with CONSISTENCY LEVEL [ONE] 

DEBUG ACHILLES_DML_STATEMENT@:truncateTable Simple query : [TRUNCATE table1] with CONSISTENCY LEVEL [ALL]
</pre>

Please notice the `TRUNCATE table1` query issued **before** and **after** the test for clean up.

