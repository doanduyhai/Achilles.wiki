**Achilles** provides some end points to integrate easily with Spring.

## XML Config
For XML config lovers, **Achilles** exposes a `PersistenceManagerFactoryBean`. To use them, just declare the factory in your XML config file:


```xml
<bean id="achillesPersistenceManagerFactoryBean" 	
class="info.archinnov.achilles.integration.spring.PersistenceManagerFactoryBean">
	<property name="cluster" ref="cluster"/>
	
	<property name="entityPackages" value="com.mypackage.entity"/>

	<property name="keyspaceName" value="my_keyspace"/>

	<property name="consistencyLevelReadDefault" value="ONE"/>
	<property name="consistencyLevelWriteDefault" value="QUORUM"/>

	...
</bean>
```

## Java Config

 For those who configure their beans through Java code, you need to configure the `PersistenceManager` manually. Sample configuration file is provided: `info.archinnov.achilles.integration.spring.PersistenceManagerJavaConfigSample`

> WARNING: the below code is just a SAMPLE. You need to adapt it with your own configuration. Just copying-pasting won't work

```java

import static info.archinnov.achilles.configuration.ConfigurationParameters.*;
...
@Configuration
public class PersistenceManagerJavaConfigSample
{

    @Value("#{cassandraProperties['achilles.entity.packages']}")
    private String entityPackages;

    @Autowired
    private Cluster cluster;
    
    @Autowired
    private Session session;
    
        
    @Value("#{cassandraProperties['achilles.cassandra.keyspace.name']}")
    private String keyspaceName;

    @Autowired
    private JacksonMapperFactory jacksonMapperFactory;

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
