 Usually it is an anti-pattern to let a framework, whatever it is, to manage automatically the database schema for you. 
Frameworks can generate delta set but it is the responsibility of operational team to validate schema changes and put the in production.

For this reason it is recommended to set the parameter **FORCE_TABLE_CREATION** to **false** in production. The default value is set to **false** anyway so people don't get bitten by error.

Nevertheless there is one type of schema update that can be generated automatically and harmlessly: _addition of new columns_

We still consider it is not a good practice, however since the risk of data corruption is null (you only add new columns, existing columns are unchanged) and it has been requested by some users, so we made it optional.
 

To enable the dynamic schema update, just set the parameter **ENABLE_SCHEMA_UPDATE** to **true**. This will apply to **all entities**.

At bootstrap time, whenever **Achilles** finds a property annotated with **`@Column`** but does not exist in **Cassandra**, it will issue
an `ALTER TABLE ADD` statement to add this new column. 
 
 If you want to have a finer grain control on which entity is allowed to have dynamic schema update and which not, pass
a map of <String,Boolean> as value for the parameter **ENABLE_SCHEMA_UPDATE_FOR_TABLES**.

Example:

```java

    Cluster cluster = ...;
    
    Map<String,Boolean> schemaUpdateForTables = new HashMap<>();
    
    schemaUpdateForTables.put("user",false);
    schemaUpdateForTables.put("preferences",true);
    
    PersistenceManagerFactoryBuilder.builder(cluser)
      .enableSchemaUpdateForTables(schemaUpdateForTables)
      ...
      .build();
```

Logs at runtime:

<pre>
DEBUG ACHILLES_DDL_SCRIPT@:addNewPropertiesToBuilder 
	ALTER TABLE preferences ADD building_number int 
</pre>
 
 
 
 
 


