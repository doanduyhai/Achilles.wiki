### Test Resources

For TDD lovers, **Achilles** comes along with a **JUnit** rule to start an embedded Cassandra server in memory and bootstrap the framework.

 The rule extends JUnit `ExternalResource` and exposes the following methods:

```java
public class AchillesCQLResource
{
	public AchillesCQLResource(String entityPackages, String... tables){...}

	public AchillesCQLResource(String entityPackages, Steps cleanUpSteps, String... tables){...}

	public Session getNativeSession();

	public CQLEntityManagerFactory getFactory();

	public CQLEntityManager getEm();
} 

public class AchillesThriftResource
{
	public AchillesThriftResource(String entityPackages, String... tables){...}

	public AchillesThriftResource(String entityPackages, Steps cleanUpSteps, String... tables){...}

	public Cluster getCluster();

	public Keyspace getKeyspace();

	public ThriftEntityManagerFactory getFactory();

	public ThriftEntityManager getEm();
}
```

As exposed above, there is a one test resource for each implementation (CQL/Thrift). The constructor accepts:

1. **entityPackages**: list of packages, separated by comma, for entity discovery.
    Example: `com.myproject.entity,com.myproject.core.entity`

2. **cleanUpSteps**: enum class indicating when tables truncate should be performed. 3 possible values `BEFORE_TEST`,`AFTER_TEST`,`BOTH`. Default value = `BOTH`

3. **tables**: list of tables/column families to be truncated before/after each test

<br/>
### Usage 

 Below is a sample code to demonstrate how to use **Achilles** rules
```java
public class MyTest
{

	@Rule
	public AchillesCQLResource resource = new AchillesCQLResource
	("com.project.entity",Steps.BOTH, "table1","anotherTable");

	private CQLEntityManager em = resource.getEm();

	@Test
	public void should_do_something() throws Exception
	{
		...
		em.persist(myEntity);
		...
	}
}
```

 In the log file, if the logger `ACHILLES_DML_STATEMENT` is activated, we can see:

<pre>
DEBUG [20:29:05,294][] ACHILLES_DML_STATEMENT@:truncateTable Simple query : [truncate table1] with CONSISTENCY LEVEL [ALL] 

DEBUG [20:29:05,176][] ACHILLES_DML_STATEMENT@:logDMLStatement Prepared statement : [INSERT INTO table1(id,age_in_years,name,label,preferences) VALUES (?,?,?,?,?);] with CONSISTENCY LEVEL [ONE] 
DEBUG [20:29:05,193][] ACHILLES_DML_STATEMENT@:logDMLStatement Prepared statement : [UPDATE achilles_counter_table SET counter_value = counter_value + ? WHERE fqcn = ? AND primary_key = ? AND property_name = ?] with CONSISTENCY LEVEL [ONE] 

DEBUG [20:29:05,294][] ACHILLES_DML_STATEMENT@:truncateTable Simple query : [truncate table1] with CONSISTENCY LEVEL [ALL]
</pre>

Please notice the `truncate table1` query issued **before** and **after** the test for clean up.

