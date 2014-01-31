**Achilles** provides some end points to integrate easily with Spring.

## XML Config
For XML config lovers, **Achilles** exposes a `PersistenceManagerFactoryBean`. To use them, just declare the factory in your XML config file:


```xml
<!-- Configuration with contactPoints,port and keyspace -->
<bean id="achillesPersistenceManagerFactoryBean" 	
class="info.archinnov.achilles.integration.spring.PersistenceManagerFactoryBean">
	<property name="entityPackages" value="com.mypackage.entity"/>

	<property name="contactPoints" value="localhost"/>
	<property name="port" value="9042"/>
	<property name="keyspaceName" value="my_keyspace"/>

	<property name="consistencyLevelReadDefault" value="ONE"/>
	<property name="consistencyLevelWriteDefault" value="QUORUM"/>

	...
</bean>

<!-- Configuration with cluster and session -->
<bean id="achillesPersistenceManagerFactoryBean" 	
class="info.archinnov.achilles.integration.spring.PersistenceManagerFactoryBean">
	<property name="entityPackages" value="com.mypackage.entity"/>

	<property name="cluster" ref="cluster"/>
	<property name="session" ref="session"/>

	<property name="consistencyLevelReadDefault" value="ONE"/>
	<property name="consistencyLevelWriteDefault" value="QUORUM"/>

	...
</bean>
```

## Java Config

 For those who configure their beans through Java code, you need to configure the `PersistenceManager` manually. Sample configuration file is provided: `info.archinnov.achilles.integration.spring.PersistenceManagerJavaConfigSample`

```java
import static info.archinnov.achilles.configuration.ConfigurationParameters.*;
...
@Configuration
public class PersistenceManagerJavaConfigSample
{

    @Value("#{cassandraProperties['achilles.entity.packages']}")
    private String entityPackages;

    @Value("#{cassandraProperties['achilles.cassandra.connection.contactPoints']}")
    private String contactPoints;

    @Value("#{cassandraProperties['achilles.cassandra.connection.port']}")
    private Integer port;

    @Value("#{cassandraProperties['achilles.cassandra.keyspace.name']}")
    private String keyspaceName;

    @Autowired
    private RetryPolicy retryPolicy;

    @Autowired
    private LoadBalancingPolicy loadBalancingPolicy;

    @Autowired
    private ReconnectionPolicy reconnectionPolicy;

    @Value("#{cassandraProperties['achilles.cassandra.username']}")
    private String username;

    @Value("#{cassandraProperties['achilles.cassandra.password']}")
    private String password;

    @Value("#{cassandraProperties['achilles.cassandra.disable.jmx']}")
    private boolean disableJmx;

    @Value("#{cassandraProperties['achilles.cassandra.disable.metrics']}")
    private boolean disableMetrics;

    @Value("#{cassandraProperties['achilles.cassandra.ssl.enabled']}")
    private boolean sslEnabled;

    @Autowired
    private SSLOptions sslOptions;

    @Autowired
    private ObjectMapperFactory objecMapperFactory;

    @Autowired
    private List<Interceptor<?>> eventInterceptors;

    @Value("#{cassandraProperties['achilles.consistency.read.default']}")
    private String consistencyLevelReadDefault;

    @Value("#{cassandraProperties['achilles.consistency.write.default']}")
    private String consistencyLevelWriteDefault;

    @Value("#{cassandraProperties['achilles.consistency.read.map']}")
    private String consistencyLevelReadMap;

    @Value("#{cassandraProperties['achilles.consistency.write.map']}")
    private String consistencyLevelWriteMap;

    @Value("#{cassandraProperties['achilles.ddl.force.table.creation']}")
    private String forceTableCreation;

    private PersistenceManagerFactory pmf;

    @PostConstruct
    public void initialize()
    {
        Map<String, Object> configMap = extractConfigParams();
        pmf = PersistenceManagerFactory.PersistenceManagerFactoryBuilder.build(configMap);
    }

    @Bean
    public PersistenceManager getPersistenceManager()
    {
        return pmf.createPersistenceManager();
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

#Cluster
achilles.cassandra.connection.contactPoints = localhost
achilles.cassandra.connection.point = 9042
achilles.cassandra.keyspace.name = achilles

#Credentials
achilles.cassandra.username = xxxx
achilles.cassandra.password = xxx

#Metrics
achilles.cassandra.disable.jmx = true
achilles.cassandra.disable.metrics = true

#SSL
achilles.cassandra.ssl.enabled = true

# Consistency Levels
achilles.consistency.read.default = ONE
achilles.consistency.write.default = QUORUM

# DDL 
achilles.ddl.force.table.creation = true

```

## Usage

 Once the factory is configured, either with XML or java config, you just need to inject it in the target service:

```java
public class MyService {

	@Inject
	private PersistenceManager manager;
	
	...
}
```