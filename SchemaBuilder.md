
Similar to the **`QueryBuilder`**, you can now create DDL statement using **Achilles**' **`SchemaBuilder`**

# Table creation
### Creating a table

```java
  SchemaBuilder.createTable("test_keyspace","my_table")
    .addPartitionKey("id", DataType.bigint())
    .addColumn("name", DataType.text())
    .build();
```

### Creating a clustered table

```java
  SchemaBuilder.createTable("test_keyspace","users_timeline")
    .addPartitionKey("country", DataType.text())
    .addPartitionKey("user_id", DataType.bigint())
    .addClusteringKey("tweet_id", DataType.timeuuid())
    .addColumn("tweet_content", DataType.text())
    .withOptions()
    .clusteringOrder(new Create.Options.ClusteringOrder("tweet_id", DESC))    
    .build();
```

### Creating a table with table options

```java
  SchemaBuilder.createTable("test_keyspace","my_table")
    .addPartitionKey("id", DataType.bigint())
    .addColumn("name", DataType.text())
    .withOptions()
    .compactStorage(true)
    .bloomFilterFPChance(0.01)
    .caching(ROWS_ONLY)
    .comment("This is a comment")
    .compactionOptions(TableOptions.CompactionOptions.leveledStrategy().ssTableSizeInMB(160))
    .compressionOptions(TableOptions.CompressionOptions.lz4())
    .dcLocalReadRepairChance(0.21)
    .defaultTimeToLive(100)
    .gcGraceSeconds(9999L)
    .indexInterval(512)
    .memtableFlushPeriodInMillis(12L)
    .populateIOOnCacheFlush(true)
    .replicateOnWrite(true)
    .speculativeRetry(TableOptions.SpeculativeRetryValue.always())
    .build();
```

# Table update
### Add a new column to an existing table

```java
  SchemaBuilder.alterTable("test_keyspace", "users")
    .addColumn("address")
    .type(DataType.ascii());
```

### Rename a column name for an existing table

 Renaming is only allowed for columns belonging to the primary key 
 
```java
  SchemaBuilder.alterTable("test_keyspace", "users")
    .renameColumn("address")
    .to("address_line_1");
```

### Changing the type of an existing column (DANGEROUS)
 
```java
  SchemaBuilder.alterTable("test_keyspace", "users")
    .alterColumn("address")
    .type(DataType.text());
```
 
### Dropping an existing column

 It is possible to drop an existing column in a table, provided this column does not belong to the primary key
 
```java
  SchemaBuilder.alterTable("test_keyspace", "users")
    .dropColumn("address");
``` 

### Changing table options

```java
  SchemaBuilder.("test_keyspace", "users")
    .withOptions()
    .bloomFilterFPChance(0.01)
    .caching(ROWS_ONLY)
    .comment("This is a comment")
    .compactionOptions(TableOptions.CompactionOptions.leveledStrategy().ssTableSizeInMB(160))
    .compressionOptions(TableOptions.CompressionOptions.lz4())
    .dcLocalReadRepairChance(0.21)
    .defaultTimeToLive(100)
    .gcGraceSeconds(9999L)
    .indexInterval(512)
    .memtableFlushPeriodInMillis(12L)
    .populateIOOnCacheFlush(true)
    .replicateOnWrite(true)
    .speculativeRetry(TableOptions.SpeculativeRetryValue.always())
    .build();
```

# Table deletion

```java
  SchemaBuilder.dropTable("test_keyspace", "users")
    .build();
```
