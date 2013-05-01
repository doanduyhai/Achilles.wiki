**Achilles** provides some end points to integrate easily with Spring.

### XML Config
For XML config lovers, **Achilles** exposes a `ThriftEntityManagerFactoryBean`. To use it, just declare the bean in your XML config file:

```xml
 <!-- Configuration with HECTOR cluster and keyspace -->
<bean id="achillesEntityManagerFactoryBean" class="info.archinnov.achilles.integration.spring.ThriftEntityManagerFactoryBean">
	<property name="keyspace" ref="cassandraKeyspace"/>
	<property name="cluster" ref="cassandraCluster"/>
	<property name="entityPackages" value="com.mypackage.entity"/>
	<property name="forceColumnFamilyCreation" value="true" />
	<property name="ensureJoinConsistency" value="false" />
	...
</bean>

<!-- Configuration with host and cluster/keyspace name -->
<bean id="achillesEntityManagerFactoryBean" class="info.archinnov.achilles.integration.spring.ThriftEntityManagerFactoryBean">
	<property name="cassandraHost" value="localhost:9160"/>
	<property name="clusterName" value="achillesCluster"/>
	<property name="keyspaceName" value="achilles"/>
	<property name="entityPackages" value="com.mypackage.entity"/>
	<property name="forceColumnFamilyCreation" value="true" />
	<property name="ensureJoinConsistency" value="false" />
	...
</bean>
```
### Java Config

 For those who configure their beans through Java code, you just need to add the package _**info.archinnov.achilles.integration.spring**_ to your base package so Spring will detect the `ThriftEntityManagerJavaConfig` class

```xml
	<context:component-scan base-package="org.example,info.archinnov.achilles.integration.spring"> 
```