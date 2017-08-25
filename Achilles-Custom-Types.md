Below is a list of all **Achilles** annotations

<ul>
  <li><a href="#analyzerclass"><strong>AnalyzerClass</strong></a></li>
  <li><a href="#cassandrashutdownhook"><strong>CassandraShutdownHook</strong></a></li>
  <li><a href="#cassandraversion"><strong>CassandraVersion</strong></a></li>
  <li><a href="#codec"><strong>Codec</strong></a></li>
  <li><a href="#codecsignature"><strong>CodecSignature</strong></a></li>
  <li><a href="#columnmappingstrategy"><strong>ColumnMappingStrategy</strong></a></li>
  <li><a href="#encoding"><strong>Encoding</strong></a></li>
  <li><a href="#empty"><strong>Empty</strong></a></li>
  <li><a href="#indexmode"><strong>IndexMode</strong></a></li>
  <li><a href="#insertstrategy"><strong>InsertStrategy</strong></a></li>
  <li><a href="#interceptor"><strong>Interceptor</strong></a></li>
  <li><a href="#lwtresultlistener"><strong>LWTResultListener</strong></a></li>
  <li><a href="#namingstrategy"><strong>NamingStrategy</strong></a></li>
  <li><a href="#normalization"><strong>Normalization</strong></a></li>
  <li><a href="#schemanameprovider"><strong>SchemaNameProvider</strong></a></li>
  <li><a href="#tuple"><strong>Tuplexxx</strong></a></li>
  <li><a href="#typedmap"><strong>TypedMap</strong></a></li>
  <li><a href="#json"><strong>JSON</strong></a></li>
  <li><a href="#materializedview"><strong>MaterializedView</strong></a></li>
  <li><a href="#partitionkey"><strong>PartitionKey</strong></a></li>
  <li><a href="#runtimecodec"><strong>RuntimeCodec</strong></a></li>
  <li><a href="#sasi"><strong>SASI</strong></a></li>
  <li><a href="#static"><strong>Static</strong></a></li>
  <li><a href="#strategy"><strong>Strategy</strong></a></li>
  <li><a href="#ttl"><strong>TTL</strong></a></li>
  <li><a href="#table"><strong>Table</strong></a></li>
  <li><a href="#timeuuid"><strong>TimeUUID</strong></a></li>
  <li><a href="#transient"><strong>Transient</strong></a></li>
  <li><a href="#udt"><strong>UDT</strong></a></li>    
</ul>


<h4 id="analyzerclass">AnalyzerClass</h4>

Analyzer class to be used for **[SASI]** support. Possible values are:

<ul>
    <li><strong>NO_OP_ANALYSER</strong> (DEFAULT): do not analyze the input</li>
    <li><strong>NON_TOKENIZING_ANALYZER</strong>: only valid for text/ascii data types.
    Do not tokenize the input.
    Normalization by lowercase/uppercase is allowed</li>
    <li><strong>STANDARD_ANALYZER</strong>: only valid for text/ascii data types.
    Split the input text into tokens, using the locale defined by attribute 'locale'
    Normalization by lowercase/uppercase is allowed</li>
</ul>

<br/>

<h4 id="cassandrashutdownhook">CassandraShutdownHook</h4>

Shutdown hook to control when to shutdown the embedded Cassandra process.

```java

    CassandraShutDownHook shutdownHook = new CassandraShutDownHook();

    Session session = CassandraEmbeddedServerBuilder.builder()
        .withShutdownHook(shutdownHook)
        ...
        .buildNativeSession();

    ...

    shutdownHook.shutdownNow();
```

**Please note that upon call on `shutdownNow()`, Achilles will trigger the shutdown of:**

<ul>
    <li><strong>the embedded Cassandra server</strong></li>
    <li><strong>the associated Cluster object</strong></li>
    <li><strong>the associated Session object</strong></li>
</ul>

<br/>

<h4 id="cassandraversion">CassandraVersion</h4>

This is an enum used to declare the **Cassandra** version you're using for compile to [configure Achilles at compile time].


```java

    @CompileTimeConfig(cassandraVersion = CassandraVersion.CASSANDRA_3_0_X)
    public interface AchillesConfig {
    
    }
```

Depending on the chosen version, **Achilles** will generate appropriate DSL code.

<br/>

<h4 id="codec">Codec</h4>

Define a codec to transform a source type into a target type. <br/>
The source type can be any Java type. The target type should be a Java type supported by Cassandra <br/>

```java

    public interface Codec<FROM, TO> {
    
        Class<FROM> sourceType();
    
        Class<TO> targetType();
    
        TO encode(FROM fromJava) throws AchillesTranscodingException;
    
        FROM decode(TO fromCassandra) throws AchillesTranscodingException;
    }
    
```

<br/>
<br/>
Example of <strong>LongToString</strong> codec:

```java

    public class LongToString implements Codec<Long,String> {
        @Override
        public Class<Long> sourceType() {
            return Long.class;
        }
    
        @Override
        public Class<String> targetType() {
            return String.class;
        }
    
        @Override
        public String encode(Long fromJava) throws AchillesTranscodingException {
            return fromJava.toString();
        }
        
        @Override
        public Long decode(String fromCassandra) throws AchillesTranscodingException {
            return Long.parseLong(fromCassandra);
        }
    }
```

<br/>

<h4 id="codecsignature">CodecSignature</h4>

Utility class to identify uniquely a codec. A codec signature is composed of:

* **sourceType**
* **targetType** 
* optionally, **codecName** if provided

See **[Runtime Codec]** for more details

<br/>

<h4 id="columnmappingstrategy">ColumnMappingStrategy</h4>

You can specify the column mapping strategy at compile time using the **`@CompileTimeConfig`** annotation:


```java

    @CompileTimeConfig(cassandraVersion = CassandraVersion.CASSANDRA_3_0_X, columnMappingStrategy = ColumnMappingStrategy.IMPLICIT)
    public interface AchillesConfig {
    
    }
```

The default behavior is **`ColumnMappingStrategy.EXPLICIT`**

See **[Column Mapping Strategy]** for more details

<br/>

<h4 id="encoding">Encoding</h4>

Define the encoding type for enum values. 2 choices are available:

 1. `info.archinnov.achilles.annotations.Enumerated.Encoding.NAME` encode enum using their `name()`
 1. `info.archinnov.achilles.annotations.Enumerated.Encoding.ORDINAL` encode enum using their `ordinal()`

 More details on **[Enum type]**

<br/>

<h4 id="empty">Empty</h4>

It is just a marker enum for asynchronous operations. Sometimes an operation does not return any meaningful result 
(like `deleteById(...)` or `insert(...)`). 
Still we need to be able to ensure that the asynchronous operation has been executed correctly by calling `get()`. 
If the execution has been successful, the singleton **`Empty`** is returned, otherwise an exception is raised
 
For more details, please check **[Asynchronous Operations]** 

<br/>

<h4 id="indexmode">IndexMode</h4>

Indexing mode for **[SASI]**. Possible values are:

<ul>
    <li><strong>PREFIX</strong> (DEFAULT): allows search on prefix for text/ascii data types.
    Default and only valid index mode for non-text data types</li>
    <li><strong>CONTAINS</strong>: allows search on prefix, suffix and substring for text/ascii data types.
    Invalid for non-text data types</li>
    <li><strong>SPARSE</strong>: only valid for non-text data types.
    SPARSE mode is optimized for low-cardinality e.g. for indexed values having
    <strong>5 or less</strong> corresponding rows. If there are more than 5 CQL rows having
    this index value, SASI will complain by throwing an exception</li>
</ul>

<br/>

<h4 id="insertstrategy">InsertStrategy</h4>

Define the insert strategy on an entity. Right now only 2 values are possible:
 
 1. `info.archinnov.achilles.type.InsertStrategy.NOT_NULL_FIELDS`
 2. `info.archinnov.achilles.type.InsertStrategy.ALL_FIELDS`

 Upon call to `insert()`, depending on the chosen strategy **Achilles** will
 
 1. insert all fields on the entity, even if they are null
 2. insert only **non null** fields of the entity 

Check here for more details on the **[Insert strategy]**

<br/>

<h4 id="interceptor">Interceptor</h4>

 This is an interface defining the contract for a lifecycle interceptor. For more details, please check **[Interceptors]**

```java

    public interface Interceptor<T> 
    {
        boolean acceptEntity(Class<?> entityClass);
        
        public void onEvent(T entity);
    
        public List<Event> events();
    }

```
<br/>

<h4 id="lwtresultlistener">LWTResultListener</h4>

For all LWT operations, **Cassandra** returns an `[applied]` boolean column telling whether the operation has been successful or not. If a LWT update operation failed, **Cassandra** also returns the current values that differ from the ones used by the LWT update.

To intercepts the LWT operation result and current values, you can register a **`LWTResultListener`** using the **`Options`** API (see above)

The signature of the **`LWTResultListener`** is:

```java

    public interface LWTResultListener {

        default void onSuccess() {
            // Do nothing
        }

        void onError(LWTResult lwtResult);
    }
    
```

The **`LWTResult`** type is defined as:

```java

    public class LWTResult {
            private final Operation operation;
            private final TypedMap currentValues;
    
            public LWTResult(Operation operation, TypedMap currentValues) {
                this.operation = operation;
                this.currentValues = currentValues;
            }
    
            ...
    
            public static enum Operation {INSERT, UPDATE}
        }
        
```

For more details on LWT operations, please refer to **[Lightweight Transaction]**

<br/>

<h4 id="namingstrategy">NamingStrategy</h4>

Define the naming strategy for the keyspace, table and column name. There are 3 possible strategies:
 
<ol>
    <li><strong>SNAKE_CASE</strong>: transform all schema name using <a href="http://en.wikipedia.org/wiki/Snake_case" target="blank_">snake case</a></li>
    <li><strong>CASE_SENSITIVE</strong>: enclose the name between double quotes (") for escaping the case</li>
    <li><strong>LOWER_CASE</strong>: transform the name to lower case</li>
</ol>
  
Check here for more details on the **[Naming strategy]**


<br/>

<h4 id="normalization">Normalization</h4>

Text normalization mode for **[SASI]**. Possible values are:

<ul>
    <li><strong>NONE</strong> (DEFAULT): no normalization</li>
    <li><strong>LOWERCASE</strong>: normalize input text and search term to lower case</li>
    <li><strong>UPPERCASE</strong>: normalize input text and search term to upper case</li>
</ul>
     
<br/>

<h4 id="schemanameprovider">SchemaNameProvider</h4>

This is an interface to be implemented to provide dynamic binding of keyspace/table name at runtime.
The interface is

```java

	public interface SchemaNameProvider {
	
		/**
		 * Provide keyspace name for entity class
		 */
		<T> String keyspaceFor(Class<T> entityClass);
	
		/**
		 * Provide table name for entity class
		 */
		<T> String tableNameFor(Class<T> entityClass);
	}

```
The provider can be used with **[CRUD API]** and **[DSL API]** 

<br/>

<h4 id="tuple">Tuples</h4>

 Since **Cassandra** supports tuple type and the **Java driver** only exposes a `com.datastax.driver.core.TupleValue`, 
**Achilles** introduces **`Tuple1`**, **`Tuple2`**, ..., **`Tuple10`** types. They all extends the **`Tuple`** interface
and exposes the following methods:

```java
    
    //Get all tuple values, in the correct order
    public List<Object> values();
    
    //Return the 1st component of the tuple
    public A _1();
    
    //Return the 2nd component of the tuple
    public B _2();
    
    ...
    
    //Return the 10th component of the tuple
    public J _10();    

```

> Internally, **Achilles** will perform automatic conversion between those tuple types to/from 
`com.datastax.driver.core.TupleValue` so that you can use them directly in your entities

```java

    @Table
    public class Entity {
    
        @Column
        private Tuple3<String, List<String>, Long> tuple3;
        
         ...
    }
    
```

> Note: in the above example, there is no need to add **`@Frozen`** on the **`List<String>`**
because all tuples are frozen by default.

<br/>

<h4 id="typedmap">TypedMap</h4>

 The native query API used to return a `Map<String,Object>` as result. It is not very user-friendly because it forces you do manual type casting. Example:
 
```java
	
	Map<String,Object> columns = manager.nativeQuery("SELECT * FROM users WHERE userId = 10").getFirst();
	
	String name = (String)columns.get("name");  // BAD !
	Long age = (Long)columns.get("age"); // BAD !
```

 **`TypedMap`** is just an extension of `Map<String,Object>` offering two extras methods for convenience:
 
```java 
	
	@SuppressWarnings("unchecked")
	public <T> T getTyped(String key) {
		T value = null;
		if (super.containsKey(key) && super.get(key) != null) {
			value = (T) super.get(key);
			return value;
		}
		return value;
	}

	public <T> T getTypedOr(String key, T defaultValue) {
		if (super.containsKey(key)) {
			return getTyped(key);
		} else {
			return defaultValue;
		}
	}
```

 Of course there is no magic, the dirty casting you no longer do, `getTyped()` will do it for you. The target type is passed at runtime while calling the method. `getTypedOr()` lets you provide a fall-back value.
 
 Example of usage:
 
```java
	
	TypedMap columns = manager.nativeQuery("SELECT * FROM users WHERE userId = 10").first();
	
	// Explicit type (String) is passed to method invocation
	String name = columns.<String>getTyped("name");
	
	// No need to provide explicit type. The compiler will infer type in this case
	Long age = columns.get("age");
```

[configure Achilles at compile time]: https://github.com/doanduyhai/Achilles/wiki/Compile-Time-Config
[Column Mapping Strategy]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#column-mapping-strategy
[CRUD API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#crud
[DSL API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#dsl 
[Interceptors]: https://github.com/doanduyhai/Achilles/wiki/Interceptors#introduction
[Lightweight Transaction]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction
[Insert strategy]: https://github.com/doanduyhai/Achilles/wiki/Insert-Strategy
[Enum type]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#enum-type 
[Naming strategy]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#naming-strategy
[Asynchronous Operations]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations
[Runtime Codec]: https://github.com/doanduyhai/Achilles/wiki/Codec-System#runtime-codec
[SASI]: http://www.doanduyhai.com/blog/?p=2058