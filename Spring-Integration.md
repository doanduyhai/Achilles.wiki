**Achilles** provides some end points to integrate easily with Spring.

### XML Config
For XML config lovers, **Achilles** exposes a `ThriftEntityManagerFactoryBean`. To use it, just declare the bean in your XML config file:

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

	<property name="achilles.consistency.read.default" value="ONE"/>
	<property name="achilles.consistency.write.default" value="QUORUM"/>

	<property name="achilles.consistency.read.map" value="readConsistencyMap"/>
	<property name="achilles.consistency.write.map" value="writeConsistencyMap"/>

	<property name="achilles.json.object.mapper.factory" value-ref="mapperFactory" />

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

	<property name="achilles.consistency.read.default" value="ONE"/>
	<property name="achilles.consistency.write.default" value="QUORUM"/>

	<property name="achilles.consistency.read.map" value="readConsistencyMap"/>
	<property name="achilles.consistency.write.map" value="writeConsistencyMap"/>

	<property name="achilles.json.object.mapper.factory" value-ref="mapperFactory" />

	<property name="forceColumnFamilyCreation" value="true" />
	<property name="ensureJoinConsistency" value="false" />
	...
</bean>
```

 Usage:

```java
public class MyService {

	@Inject
	private ThriftEntityManager em;
	
	...
}
```
### Java Config

 For those who configure their beans through Java code, you just need to add the package _**info.archinnov.achilles.integration.spring**_ to your base package so Spring will detect the `ThriftEntityManagerJavaConfig` class

```xml
	<context:component-scan base-package="org.example,info.archinnov.achilles.integration.spring"> 
```