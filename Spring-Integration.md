**Achilles** provides some end points to integrate easily with Spring.

### XML Config
For XML config lovers, **Achilles** exposes a `ThriftEntityManagerFactoryBean`. To use it, just declare the factory in your XML config file:

```xml


<!-- Read Consistency Map -->
<map id="readConsistencyMap" key-type="java.lang.String" value-type="java.lang.String">
	<entry key="columnFamily1" value="ONE" />
	<entry key="columnFamily2" value="TWO" />
	...
</map>

<!-- Write Consistency Map -->
<map id="writeConsistencyMap" key-type="java.lang.String" value-type="java.lang.String">
	<entry key="columnFamily1" value="QUORUM" />
	<entry key="columnFamily2" value="ALL" />
	...
</map>

<!-- Configuration with HECTOR cluster and keyspace -->
<bean id="achillesEntityManagerFactoryBean" class="info.archinnov.achilles.integration.spring.ThriftEntityManagerFactoryBean"
	init-method="initialize">
	<property name="entityPackages" value="com.mypackage.entity"/>

	<property name="keyspace" ref="cassandraKeyspace"/>
	<property name="cluster" ref="cassandraCluster"/>

	<property name="objectMapper" value-ref="objectMapper" />

	<property name="consistencyLevelReadDefault" value="ONE"/>
	<property name="consistencyLevelWriteDefault" value="QUORUM"/>

	<property name="consistencyLevelReadMap" value="readConsistencyMap"/>
	<property name="consistencyLevelWriteMap" value="writeConsistencyMap"/>

	<property name="forceColumnFamilyCreation" value="true" />
	<property name="ensureJoinConsistency" value="false" />
	...
</bean>

<!-- Configuration with host and cluster/keyspace name -->
<bean id="achillesEntityManagerFactoryBean" class="info.archinnov.achilles.integration.spring.ThriftEntityManagerFactoryBean"
	init-method="initialize">
	<property name="entityPackages" value="com.mypackage.entity"/>

	<property name="cassandraHost" value="localhost:9160"/>
	<property name="clusterName" value="achillesCluster"/>
	<property name="keyspaceName" value="achilles"/>

	<property name="objectMapper" value-ref="objectMapper" />

	<property name="consistencyLevelReadDefault" value="ONE"/>
	<property name="consistencyLevelWriteDefault" value="QUORUM"/>

	<property name="consistencyLevelReadMap" value="readConsistencyMap"/>
	<property name="consistencyLevelWriteMap" value="writeConsistencyMap"/>

	<property name="forceColumnFamilyCreation" value="true" />
	<property name="ensureJoinConsistency" value="false" />
	...
</bean>
```

### Java Config

 For those who configure their beans through Java code, you need to configure the `ThriftEntityManager` manually. A sample configuration file is provided: `info.archinnov.achilles.integration.spring.ThriftEntityManagerJavaConfigSample`

```java
import static info.archinnov.achilles.configuration.ConfigurationParameters.*;
...

@Configuration
public class ThriftEntityManagerJavaConfigSample
{
	@Value("#{cassandraProperties['achilles.entity.packages']}")
	private String entityPackages;

	@Autowired(required = true)
	private Cluster cluster;

	@Autowired(required = true)
	private Keyspace keyspace;

	@Autowired
	private ObjectMapperFactory objecMapperFactory;

	@Value("#{cassandraProperties['achilles.consistency.read.default']}")
	private String consistencyLevelReadDefault;

	@Value("#{cassandraProperties['achilles.consistency.write.default']}")
	private String consistencyLevelWriteDefault;

	@Value("#{cassandraProperties['achilles.consistency.read.map']}")
	private String consistencyLevelReadMap;

	@Value("#{cassandraProperties['achilles.consistency.write.map']}")
	private String consistencyLevelWriteMap;

	@Value("#{cassandraProperties['achilles.ddl.force.column.family.creation']}")
	private String forceColumnFamilyCreation;

	@Value("#{cassandraProperties['achilles.consistency.join.check']}")
	private String ensureJoinConsistency;

	private ThriftEntityManagerFactory emf;

	@PostConstruct
	public void initialize()
	{
		Map<String, Object> configMap = extractConfigParams();
		emf = new ThriftEntityManagerFactory(configMap);
	}

	@Bean
	public ThriftEntityManager getEntityManager()
	{
		return (ThriftEntityManager) emf.createEntityManager();
	}

	private Map<String, Object> extractConfigParams()
	{
		...
	}

	private Map<String, String> extractConsistencyMap(String consistencyMapProperty)
	{
		...
	}
```

 The `cassandraProperties.properties` file looks like:

```text
# Entity packages
achilles.entity.packages = com.my.package1,com.my.package2

# Consistency Levels
achilles.consistency.read.default = ONE
achilles.consistency.write.default = QUORUM

achilles.consistency.read.map = columnFamily1:ONE,columnFamily2:TWO
achilles.consistency.write.map = columnFamily1:QUORUM,columnFamily2:ALL

# DDL 
achilles.ddl.force.column.family.creation = true

# Join consistency
achilles.consistency.join.check = false
```

 In the above configuration class, a new `ThriftEntityManager` is created upon each invocation of `getEntityManager()`. If you want to return the same instance reach time (Singleton), tune a little bit the configuration class:

```java
@Configuration
public class ThriftEntityManagerJavaConfigSample
{
	...
	private ThriftEntityManagerFactory emf;
	private ThriftEntityManager em;


	@PostConstruct
	public void initialize()
	{
		Map<String, Object> configMap = extractConfigParams();
		emf = new ThriftEntityManagerFactory(configMap);
		em = (ThriftEntityManager) emf.createEntityManager();
	}

	@Bean
	public ThriftEntityManager getEntityManager()
	{
		return em;
	}
}
```
### Usage

 Once the factory is configured, either with XML or java config, you just need to inject it in the target service:

```java
public class MyService {

	@Inject
	private ThriftEntityManager em;
	
	...
}
```