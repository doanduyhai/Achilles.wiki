### Test Resources

For TDD lovers, **Achilles** comes along with a **JUnit** rule to start an embedded Cassandra server in memory and bootstrap the framework.

 The rule extends JUnit `ExternalResource` and exposes the following methods:

```java
public class AchillesResource
{
	public Session getNativeSession();

	public PersistenceManagerFactory getPersistenceManagerFactory();

	public PersistenceManager getPersistenceManager();
} 
```

To obtain a resource, you should use the `AchillesResourceBuilder` builder which exposes the following methods



1. `withEntityPackage(entityPackages)`: provide a list of packages, separated by comma, for entity discovery.
    Example: `com.myproject.entity,com.myproject.core.entity`

2. `noEntityPackages()`:  You can bootstrap **Achilles** without any mapped entity and use it as a plain data mapper for your native CQL3 queries

3. `noEntityPackages(String keyspaceName)`: same as above but using the provided keyspace name

4. `keyspaceName(String keyspaceName)`: use the provided keyspace name instead of the default **achilles_test** keyspace

5. `tablesToTruncate(String...tables)`: list all tables to be truncated before or/and after each test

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
	public AchillesResource resource = AchillesResourceBuilder.withEntityPackages
	("com.project.entity").keyspaceName("myKeyspace").tablesToTruncate("table1","anotherTable").build();

	private PersistenceManager manager = resource.getPersistenceManager();

	@Test
	public void should_test_something() throws Exception
	{
		...
		manager.insert(myEntity);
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
