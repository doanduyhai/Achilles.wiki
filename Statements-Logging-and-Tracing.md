## Global statements logging

It is possible to display CQL statements in the log. For this you need to activate the `ACHILLES_DML_STATEMENT` logger.

Sample **log4j.xml** config file

```xml
<logger name="ACHILLES_DML_STATEMENT">
	<level value="DEBUG" />
</logger>
```

Expected log messages:

<pre>
Simple query : [SELECT id,count,name,value FROM clustered WHERE id=8013513484507194368 ORDER BY count ASC LIMIT 3;] with CONSISTENCY LEVEL [ONE] 
Prepared statement : [INSERT INTO clustered(id,count,name,value) VALUES (?,?,?,?);] with CONSISTENCY LEVEL [ONE] 
	 bound values: [4369116603855882908, 583011159, name, clustered_value] 
Prepared statement : [UPDATE clustered SET value=? WHERE id=? AND count=? AND name=?;] with CONSISTENCY LEVEL [ONE] 
 	 bound values: [new_clustered_value, 4945333445409206272, 1627329099, name]
</pre>

## Dynamic statements logging

It is also possible to activate **DML statements display** only on specific entities, in this case, set the log level of
those entities to **DEBUG**

```xml
<logger name="com.project.test.MyEntity">
	<level value="DEBUG" />
</logger>
```

The **DML statements display** is dynamic at runtime so if your logging framework allow dynamic update of log level (**Logback** does it) then
it is possible to activate statement logging at runtime for a short period of time for debugging purposes.

## Dynamic queries tracing  

Sometime, showing statements is not enough to diagnose performance issue. We then need to activate request tracing. But how to do without changing the code ?

**Achilles** comes to the rescue and allow **dynamic tracing activation**. Again all you need to do is changing the log level of your entity to **TRACE**

```xml
<logger name="com.project.test.MyEntity">
	<level value="TRACE" />
</logger>
```

Example of output of a Lightweight Transaction operation:

<pre>
TRACE Query tracing at host localhost/127.0.0.1:9465 with achieved consistency level null
TRACE ****************************
TRACE Description                                                                      | Source           | Source elapsed in micros | Thread na
TRACE Preparing 55b436a0-09b2-11e4-8838-4f290a9552fc                                   | /127.0.0.1       | 9501                     | Native-Tr
TRACE Parsing SELECT preferred_ip FROM system.peers WHERE peer='127.0.0.1'             | /127.0.0.1       | 14383                    | Native-Tr
TRACE Preparing statement                                                              | /127.0.0.1       | 14563                    | Native-Tr
TRACE Executing single-partition query on peers                                        | /127.0.0.1       | 14784                    | Native-Tr
TRACE Acquiring sstable references                                                     | /127.0.0.1       | 14844                    | Native-Tr
TRACE Merging memtable tombstones                                                      | /127.0.0.1       | 14887                    | Native-Tr
TRACE Skipped 0/0 non-slice-intersecting sstables, included 0 due to tombstones        | /127.0.0.1       | 14973                    | Native-Tr
TRACE Merging data from memtables and 0 sstables                                       | /127.0.0.1       | 14995                    | Native-Tr
TRACE Read 0 live and 0 tombstoned cells                                               | /127.0.0.1       | 15114                    | Native-Tr
TRACE Sending message to /127.0.0.1                                                    | /127.0.0.1       | 29531                    | WRITE-/12
TRACE Message received from /127.0.0.1                                                 | /127.0.0.1       | 31056                    | Thread-3
TRACE Parsing SELECT * FROM system.paxos WHERE row_key = 0x000000000000000a AND cf_id = c06bf433-4789-38a7-b287-f5f3a889f515 | /127.0.0.1
TRACE Preparing statement                                                              | /127.0.0.1       | 36440                    | MutationS
TRACE Executing single-partition query on paxos                                        | /127.0.0.1       | 36767                    | MutationS
TRACE Acquiring sstable references                                                     | /127.0.0.1       | 36789                    | MutationS
TRACE Merging memtable tombstones                                                      | /127.0.0.1       | 36847                    | MutationS
TRACE Skipped 0/0 non-slice-intersecting sstables, included 0 due to tombstones        | /127.0.0.1       | 36902                    | MutationS
TRACE Promising ballot 55b436a0-09b2-11e4-8838-4f290a9552fc                            | /127.0.0.1       | 37085                    | MutationS
TRACE Parsing UPDATE paxos USING TIMESTAMP 1405162227466000 AND TTL 864000 SET in_progress_ballot = 55b436a0-09b2-11e4-8838-4f290a9552fc WHERE r
TRACE Preparing statement                                                              | /127.0.0.1       | 37656                    | MutationS
TRACE Acquiring switchLock read lock                                                   | /127.0.0.1       | 39518                    | MutationS
TRACE Appending to commitlog                                                           | /127.0.0.1       | 39539                    | MutationS
TRACE Adding to paxos memtable                                                         | /127.0.0.1       | 39599                    | MutationS
TRACE Sending message to /127.0.0.1                                                    | /127.0.0.1       | 43320                    | WRITE-/12
TRACE Message received from /127.0.0.1                                                 | /127.0.0.1       | 0                        | Thread-4
TRACE Processing response from /127.0.0.1                                              | /127.0.0.1       | 0                        | RequestRe
TRACE Reading existing values for CAS precondition                                     | /127.0.0.1       | 46029                    | Native-Tr
TRACE Executing single-partition query on entity_with_enum                             | /127.0.0.1       | 47304                    | ReadStage
TRACE Acquiring sstable references                                                     | /127.0.0.1       | 47330                    | ReadStage
TRACE Merging memtable tombstones                                                      | /127.0.0.1       | 47389                    | ReadStage
TRACE Skipped 0/0 non-slice-intersecting sstables, included 0 due to tombstones        | /127.0.0.1       | 47488                    | ReadStage
TRACE CAS precondition is met; proposing client-requested updates for 55b436a0-09b2-11e4-8838-4f290a9552fc | /127.0.0.1       | 56438
TRACE Sending message to /127.0.0.1                                                    | /127.0.0.1       | 0                        | WRITE-/12
TRACE Message received from /127.0.0.1                                                 | /127.0.0.1       | 33                       | Thread-3
TRACE Parsing SELECT * FROM system.paxos WHERE row_key = 0x000000000000000a AND cf_id = c06bf433-4789-38a7-b287-f5f3a889f515 | /127.0.0.1
...
</pre>
