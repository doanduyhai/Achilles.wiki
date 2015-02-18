### Test Resources

For TDD lovers, **Achilles** comes along with a **JUnit** rule to start an embedded Cassandra server in memory and bootstrap the framework.

 The rule extends JUnit `ExternalResource` and exposes the following methods:

```java

    public class AchillesResource
    {
        public Session getNativeSession();

        public PersistenceManagerFactory getPersistenceManagerFactory();

        public PersistenceManager getPersistenceManager();

        public ScriptExecutor getScriptExecutor();
    }
```

To obtain a resource, you should use the `AchillesResourceBuilder` builder which exposes the following methods



1. `withEntityPackages(entityPackages)`: provide a list of packages, separated by comma, for entity discovery.
    Example: `com.myproject.entity,com.myproject.core.entity`

2. `withEntityClasses(List<Class<?>> entityClasses)` or `withEntityClasses(Class<?> ... entityClasses)`: provide a list of entity classes to parse for entity discovery.

3. `noEntityPackages()`:  you can bootstrap **Achilles** without any mapped entity and use it as a plain data mapper for your native CQL queries

4. `noEntityPackages(String keyspaceName)`: same as above but using the provided keyspace name

5. `withKeyspaceName(String keyspaceName)`: use the provided keyspace name instead of the default **achilles_test** keyspace

6. `withAchillesConfig(Map<ConfigurationParameters, Object> achillesConfig)`: bootstrap **Achilles** with the given configuration map

7. `withBeanValidation()`: activate Bean Validation

8. `withInterceptors(List<Interceptor<?>> interceptors)`: define a list of event interceptors 

9. `withScript(String scriptLocation)`: define the location of a CQL script in the class path to be executed on startup. You can chain many calls to this method to execute many scripts 

10. `tablesToTruncate(String...tables)`: list all tables to be truncated before or/and after each test

11. `truncateBeforeTest()`: self-explanatory

12. `truncateAfterTest()`: self-explanatory

13. `truncateBeforeAndAfterTest()`: self-explanatory. **DEFAULT** value

<br/>
### Usage 

 Below is a sample code to demonstrate how to use **Achilles** rules
```java
public class MyTest
{

	@Rule
	public AchillesResource resource = AchillesResourceBuilder.withEntityPackages
	("com.project.entity").withKeyspaceName("myKeyspace").tablesToTruncate("table1","anotherTable").build();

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

### Native session

By calling `getNativeSession()` upon the resource, you can access directly the Session object of the native Java driver. It may be
useful for triggering manual CQL statement to assert the test results


### Script executor

For some tests, we may insert test fixtures before executing the test itself. It can be done programmatically using
the native `session` object but it can become quickly cumbersome if you have many data to insert.

For those scenarios, **Achilles** exposes a `scriptExecutor` than will handle CQL script execution for you.

> The script executor also support BATCH statements in your CQL scripts

Example:

```java

    @Rule
    public AchillesResource resource = ...

    private Session session = resource.getNativeSession();

    private ScriptExecutor scriptExecutor = resource.getScriptExecutor();

     @Test
    public void should_create_chat_room() throws Exception {
        //Given
        scriptExecutor.executeScript("insert_data_first.cql");

        //When
        service.createChatRoom(...);

        //Then
        ...
    }

```

In the above example, the script executor takes a string as input, pointing to a CQL script file on the classpath.
As per Maven convention, it is recommended to put all your test CQL script into the `src/test/resources` folder

The script executor exposes other useful methods to let you execute arbitrary CQL statement as plain text or as Statement object:

```java

    /**
     * Execute plain text CQL statement and return a native ResultSet
     */
    public ResultSet execute(String statement);

    /**
     * Execute a CQL statement and return a native ResultSet
     */
    public ResultSet execute(Statement statement);

    /**
     * Execute asynchronously a plain text CQL statement and return a future of native ResultSet
     */
    public AchillesFuture<ResultSet> executeAsync(String statement);

    /**
     * Execute asynchronously a CQL statement and return a future of native ResultSet
     */
    public AchillesFuture<ResultSet> executeAsync(Statement statement)
```


