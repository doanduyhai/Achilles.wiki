 Dirty check is performed only on *proxified* entities and on all fields that are not of **Counter** type. It includes of course collections and map fields.
 
 Internally, **Achilles** intercepts all setter invocations upon mapped fields of *managed* entities and flag them as dirty. At flush time , when calling `update()`, all dirty fields are updated in **Cassandra**. This is done using atomic batch in **CQL**. All the changes will be sent at once to **Cassandra**. 

> **As a consequence of this design, internal calls inside an entity cannot be intercepted and will escape dirty check mechanism. It is thus recommended to change state of the entities using setters**
 

For **collections** and **maps**, **Achilles** tracks every change to collections and maps and will replay them in an unlogged batch at flush time.

Example:

```java

	proxy.getFollowers().add("Jonathan");
	proxy.getFollowers().addAll(asList("Sylvain", "Mickaël", "Jonathan"));
	manager.update(proxy);
	
```
 
In the log, you'll see
<pre>
ACHILLES_DML_STATEMENT@:writeDMLStartBatch ****** BATCH UNLOGGED START ****** 
ACHILLES_DML_STATEMENT@:writeDMLStartBatch  
ACHILLES_DML_STATEMENT@:writeDMLStatementLog Prepared statement : [UPDATE CompleteBean USING TTL :ttl SET followers=followers+:followers WHERE id=:id;] with CONSISTENCY LEVEL [ONE] 
ACHILLES_DML_STATEMENT@:writeDMLStatementLog 	 bound values : [0, [Jonathan], 499947837160732081] 
ACHILLES_DML_STATEMENT@:writeDMLStatementLog Prepared statement : [UPDATE CompleteBean USING TTL :ttl SET followers=followers+:followers WHERE id=:id;] with CONSISTENCY LEVEL [ONE] 
ACHILLES_DML_STATEMENT@:writeDMLStatementLog 	 bound values : [0, [Jonathan, Sylvain, Mickaël], 499947837160732081] 
ACHILLES_DML_STATEMENT@:writeDMLEndBatch  
ACHILLES_DML_STATEMENT@:writeDMLEndBatch   ****** BATCH UNLOGGED END with CONSISTENCY LEVEL [DEFAULT] ******
</pre>
 
