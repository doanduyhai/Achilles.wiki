## Parameters

**Achilles** comes with some configuration parameters in the class **`info.archinnov.achilles.configuration.ConfigurationParameters`**

#### Entity Parsing

* **ENTITY_PACKAGES** (OPTIONAL): list of java packages for entity scanning, separated by comma.
  
  Example: _my.project.entity,another.project.entity_ 

* **ENTITIES_LIST** (OPTIONAL): list of entity classes for entity scanning.

> Note: entities discovered by **ENTITY_PACKAGES**  will be merged into  entities provided by **ENTITIES_LIST**

#### DDL

* **FORCE_TABLE_CREATION** (OPTIONAL): create missing column families for entities if they are not found. **Default = 'false'**.

  If set to **false** and no column family is found for any entity, **Achilles** will raise an **AchillesInvalidColumnFamilyException**


#### Native Session

* **NATIVE_SESSION** (OPTIONAL): provide a pre-configured Java driver session instead of letting **Achilles** build it 

#### Keyspace name

* **KEYSPACE_NAME** (OPTIONAL): provide the keyspace name to connect to. If not provided, **Achilles** will use the keyspace name defined on each entity using the `keyspace` attribute of the **`@Entity`** annotation

#### JSON Serialization

* **JACKSON_MAPPER_FACTORY** (OPTIONAL): an implementation of the _info.archinnov.achilles.json.JacksonMapperFactory_ interface to build custom Jackson **ObjectMapper** based on entity class
* **JACKSON_MAPPER** (OPTIONAL): default Jackson **ObjectMapper** to use for serializing entities

If both **JACKSON_MAPPER_FACTORY** and **JACKSON_MAPPER** parameters are provided, **Achilles** will ignore the **JACKSON_MAPPER** parameter and use **JACKSON_MAPPER_FACTORY**

If none is provided, **Achilles** will use a default Jackson **ObjectMapper** with the following configuration:

1. SerializationInclusion = JsonInclude.Include.NON_NULL 
2. DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES = false 
3. AnnotationIntrospector pair : primary = JacksonAnnotationIntrospector, secondary = JaxbAnnotationIntrospector 

#### Consistency Level


* **CONSISTENCY_LEVEL_READ_DEFAULT** (OPTIONAL): default read consistency level for all entities
* **CONSISTENCY_LEVEL_WRITE_DEFAULT** (OPTIONAL): default write consistency level for all entities
* **CONSISTENCY_LEVEL_READ_MAP** (OPTIONAL): map(String,String) of read consistency levels for column families/tables

  Example:

    "columnFamily1" -> "ONE" 
    "columnFamily2" -> "QUORUM"
    ...
* **CONSISTENCY_LEVEL_WRITE_MAP** (OPTIONAL): map(String,String) of write consistency levels for column families

  Example:

    "columnFamily1" -> "ALL" 
    "columnFamily2" -> "EACH_QUORUM"
    ...


#### Events Interceptors 

* **EVENT_INTERCEPTORS** (OPTIONAL): list of events interceptors. 

#### Lossless Schema Update

* **ENABLE_SCHEMA_UPDATE** (OPTIONAL): allow `ALTER TABLE xxx ADD` statements at runtime to add missing fields to existing tables in **Cassandra**
* **ENABLE_SCHEMA_UPDATE_FOR_TABLES** (OPTIONAL): map of <KeyspaceName.TableName,Enable schema update flag>
 
> **Important**: you should provide fully qualified table name with their corresponding keyspace for this feature to work

For more details on this feature, see **[Lossless Dynamic Schema Update]**
 
#### Bean Validation

* **BEAN_VALIDATION_ENABLE** (OPTIONAL): whether to enable Bean Validation. 
* **BEAN_VALIDATION_VALIDATOR** (OPTIONAL): custom validator to be used. 

 If no validator is provided, **Achilles** will get the default validator provided by the default Validation provider.
 If Bean Validation is enabled at runtime but no default Validation provider can be found, an exception will be raised and the bootstrap is aborted

#### Prepared Statements Cache

* **PREPARED_STATEMENTS_CACHE_SIZE** (OPTIONAL): define the LRU cache size for prepared statements cache. 

By default, common operations like `insert`, `find` and `delete` are prepared before-hand for each entity class. For `update` and all operations with timestamp, since the updated fields and timestamp value are only known at runtime, **Achilless** will prepare the statements only on the fly and save them into a Guava LRU cache.

The default size is `10000` entries. Once the limit is reached, oldest prepared statements are evicted, causing **Achilles** to re-prepare them and get warnings from the Java Driver.

You can get details on the LRU cache state by putting the logger `info.archinnov.achilles.internal.statement.cache.CacheManager` on **DEBUG**

#### Proxies

* **PROXIES_WARM_UP_DISABLED** (OPTIONAL): disable **CGLIB** proxies warm-up. Default = `false`

The first time **Achilles** creates a proxy for an entity class, there is a penalty of a hundreds milli-secs (value may change from different plateforms) required for **CGLIB** to read bytecode and add the proxy to its cache.

This delay may be detrimental for real time applications that need very fast response-time.

Therefore, at bootstrap time, **Achilles** will force proxy creation for each managed entities to warm up **CGLIB**. This behavior is enabled by default.

If you want to speed up start up, you may disable this behavior. 

#### Insert Strategy

* **INSERT_STRATEGY** (OPTIONAL): define the global insert strategy for all entities. Choose between **`ConfigurationParameters.InsertStrategy.ALL_FIELDS`** and **`ConfigurationParameters.InsertStrategy.NOT_NULL_FIELDS`**.
Default value is **`ConfigurationParameters.InsertStrategy.ALL_FIELDS`**. 

For more details, please check **[Insert Strategy]**

#### OSGI Class loader

* **OSGI_CLASS_LOADER** (OPTIONAL): define the class loader to be use for entity introspection and proxies creation, instead of the default class loader.

For more details, please check **[OSGI Support]**


#### Naming Strategy

* **NAMING_STRATEGY** (OPTIONAL): define the global naming strategy to be applied to keyspace, table and column names.
If no strategy is defined, **Achilles** will fallback to  **`NamingStrategy.LOWER_CASE`**

For more details, please check **[Naming Strategy]**

#### Asynchronous Operations

* **EXECUTOR_SERVICE** (OPTIONAL): define the executor service (thread pool) to be used by **Achilles** for its internal asynchronous operations
* **DEFAULT_EXECUTOR_SERVICE_MIN_THREAD** (OPTIONAL): define the minimum thread count for the executor service used by **Achilles** for its internal asynchronous operations.
* **DEFAULT_EXECUTOR_SERVICE_MAX_THREAD** (OPTIONAL): define the maximum thread count for the executor service used by **Achilles** for its internal asynchronous operations.
* **DEFAULT_EXECUTOR_SERVICE_THREAD_KEEPALIVE** (OPTIONAL): define the duration in seconds during which a thread is kept alive before being destroyed, on the executor service used by **Achilles** for its internal asynchronous operations.
* **DEFAULT_EXECUTOR_SERVICE_QUEUE_SIZE** (OPTIONAL): define the size of the **LinkedBlockingQueue** used by the executor service used by **Achilles** for its internal asynchronous operations
* **DEFAULT_EXECUTOR_SERVICE_THREAD_FACTORY** (OPTIONAL): define the thread factory used by **Achilles** for its internal asynchronous operations.

The default thread pool will be configured as follow:

```java
    new ThreadPoolExecutor(DEFAULT_EXECUTOR_SERVICE_MIN_THREAD, DEFAULT_EXECUTOR_SERVICE_MAX_THREAD,
        DEFAULT_EXECUTOR_SERVICE_THREAD_KEEPALIVE, TimeUnit.SECONDS,
        new LinkedBlockingQueue<Runnable>(DEFAULT_EXECUTOR_SERVICE_QUEUE_SIZE),
        DEFAULT_EXECUTOR_SERVICE_THREAD_FACTORY)
```

 To close properly the thread pool on application removal, **Achilles** exposes the `PersistenceManagerFactory.shutDown()` method. 
This method is annotated with `javax.annotation.PreDestroy` so that in a managed contained, it will be invoked automatically.
Otherwise you can always manually call the `shutDown()`method.
  
For more details, please check **[Asynchronous Operations]**

***


## Configuration

 To configure **Achilles** with the above parameters, you need to provide a Map(info.archinnov.achilles.configuration.ConfigurationParameters,Object) of key/value as constructor argument to the `PersistenceManagerFactory` class.

Example:

```java
	Map<ConfigurationParameters,Object> configMap = new HashMap<ConfigurationParameters,Object>();
	
	Cluster cluster = Cluster.builder().contactPoints("localhost").withPort(9042).build();
	
	configMap.put(ENTITY_PACKAGES,"my.package1,my.package2");
	configMap.put(FORCE_TABLE_CREATION,true);

	PersistenceManagerFactory pmf = PersistenceManagerFactoryBuilder.build(configMap);
	
```

 Alternatively, you can use the the builder API from the PersistenceManagerFactory:
 
```java
 
    PersistenceManagerFactory pmFactory = PersistenceManagerFactoryBuilder.builder(cqlCluster)
                 .withEntityPackages("com.my.company.entity")
                 .withDefaultReadConsistency(ConsistencyLevel.QUORUM)
                 .withDefaultWriteConsistency(ConsistencyLevel.QUORUM)
                 .withKeyspaceName("my_keyspace")
                 .withExecutorServiceMinThreadCount(5)
                 .withExecutorServiceMaxThreadCount(10)
                 .forceTableCreation(false)
                 .build();
                 
``` 


[Insert Strategy]: https://github.com/doanduyhai/Achilles/wiki/Insert-Strategy
[Lossless Dynamic Schema Update]: https://github.com/doanduyhai/Achilles/wiki/Dynamic-Schema-Update 
[OSGI Support]: https://github.com/doanduyhai/Achilles/wiki/OSGI-Support 
[Naming Strategy]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#naming-strategy
[Asynchronous Operations]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations