### Prerequisites

 To be able to run the back-end, you need to download and install the source code of the demo using **Git** (if you don't have it, get it **[here]**

* `git clone https://github.com/doanduyhai/Achilles-Twitter-Demo/`

* Optionally, if you want to run the demo with a real **Cassandra** server, you should get and install **Cassandra** server version 1.2. It can be downloaded **[there]**. Otherwise, the demo will be run with an *embedded* **Cassandra** server

### Keyspace creation (Optional)

This step is mandatory if you choose to run a real **Cassandra** server. If you use the *embedded* version, please skip it and go to next step.

* Connect to the server using the **cqlsh** client
* Create the **achilles** keyspace with the following command: 
 
 `CREATE KEYSPACE achilles`
 
 `WITH REPLICATION = {'class':'SimpleStrategy', 'replication_factor':1};` 
 
### Running the demo back-end
 
* If you run a real **Cassandra** server, please open the `src/main/webapp/applicationContext.xml` file in the source code and **uncomment** the following section

```xml
	<!--<bean id="achillesEntityManagerFactory" class="info.archinnov.achilles.integration.spring.CQLPersistenceManagerFactoryBean">-->
		<!--<property name="entityPackages" value="info.archinnov.achilles.demo.twitter.entity"/>-->
		<!--<property name="contactPoints" value="localhost"/>-->
		<!--<property name="port" value="9042"/>-->
		<!--<property name="keyspaceName" value="achilles"/>-->
		<!--<property name="objectMapper" ref="objectMapperFactoryBean"/>-->
		<!--<property name="consistencyLevelReadDefault" value="ONE"/>-->
		<!--<property name="consistencyLevelWriteDefault" value="ONE"/>-->
		<!--<property name="forceColumnFamilyCreation" value="true" />-->
	<!--</bean>	-->

```

Then deactivate the *embedded* Cassandra by commenting this section:

```xml
  <bean id="achillesEntityManagerFactory" class="info.archinnov.achilles.demo.twitter.embedded.EmbeddedCassandraFactoryBean"/>
```
* If you run the demo with the *embedded* **Cassandra** let the `src/main/webapp/applicationContext.xml` file as it is. The *embedded* **Cassandra** is activated by default

* Go to the demo folder(it should be Achilles-Twitter-Demo) and run it with `mvn jetty:run` to start the demo back-end

### HTML client

* Open your browser at `http://localhost:8080/achillesTwitter/index.html`
* Navigate through each scenario
* If needed, click on **"Reset Database"** on the top right corner to reset the database content and restart from Scenario1


[here]: http://git-scm.com/downloads
[there]: http://cassandra.apache.org/download/