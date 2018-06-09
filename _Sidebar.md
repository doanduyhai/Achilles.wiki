[**Home**][Home]

* [Changelog]

* [Why Achilles ?][Why Achilles]

* [Architecture]

* [IDE Configuration]

* [5 minutes tutorial]

* [Quick Reference]

* [Advanced Tutorial: KillrChat]

* [Unit Testing]
    * [Test Resource]
    * [Testing Usage]
    * [Native Session]

* [Script Executor]
    * [From AchillesTestResource]
    * [Standalone Instance]
    * [Script Templates]

* [CQL Embedded Cassandra Server]

* [Achilles Versioning]

* [Configuring Achilles at compile time]

* **Bootstraping Achilles at runtime**
    * **Runtime Configuration Parameters** 
        * [Parameters]
        * [Configuration]
<br/><br/>
* **[Achilles Custom Types]**
<br/><br/>
* **[Achilles Annotations]**
<br/><br/>
* **[Supported Java Types]**
<br/><br/>
* [Table Mapping]
    * [Common rules][Common mapping rules]
    * [Column Mapping Strategy]
    * [Static columns]
    * [Collection & Map support][Entity collection and map support] 
    * [Enum Type]
    * [Counter Type]
    * [UDT Support]
    * [Tuple Types]
    * [Computed Columns]
    * [Consistency Level]
    * [Value-less Entity]
    * [TimeUUID]
    * [Secondary Index]
    * [Custom Constructor]
    * [Immutable Entity]
    * [Inheritance Mapping]
    * [Naming Strategy]     
    * [Insert Strategy]
<br/><br/>
* [Materialized View Mapping]           
<br/><br/>
* [Functions Mapping]
<br/><br/>           
* [Codec System]
    * [Definition And Usage][Codec definition and usage]
    * [Codec Declaration And Type]
        * [Codec Registry]    
        * [Runtime Codec]    
<br/><br/>    
* [DDL Script Generation]
* [Schema Generator]
* [Statement Logging and Tracing]    
    * [Dynamic Statement Logging]
    * [Dynamic Queries Tracing]
<br/><br/>
* **[Generated Classes]**     
<br/><br/>
* **Manager**
    * [Thread-safety & State]
    * [Manager API]
        * [CRUD API]    
        * [DSL API]    
        * [Indexed API]    
        * [RAW API]    
        * [Indexed Queries]    
        * [SASI]    
        * [DSE Search]    
        * [GROUP BY]    
        * [Dynamic Schema Name]    
        * [Raw Statement Generation]    
        * [Other Methods]    	
<br/><br/>
* **[Asynchronous Operations]**    
    * [Asynchronous CRUD]
    * [Asynchronous DSL]
    * [Asynchronous Query]
    * [The Empty enum]
    * [Exception Handling]
    * [Thread Pooling]
<br/><br/>
* **Consistency Level**
    * [Static definition][Consistency static definition]
    * [Runtime setting][Consistency runtime setting]
    * [Settings priority][Consistency settings priority]
<br/><br/>
* **Cassandra Options at runtime**
    * [Setting consistency at runtime]
    * [Setting TTL at runtime]
    * [Setting Timestamp at runtime]
    * [Using Lightweight Transaction]
<br/><br/>
* **[Lightweight Transaction]** (LWT)
    * [LWT for INSERT]
    * [LWT for DELETE]
    * [LWT for conditional UPDATE and DELETE]
    * [LWT result listener]
    * [LWT Serial consistency]
<br/><br/>
* **[Batch Support]**
<br/><br/>
* **JSON Serialization**
    * [Serialization default configuration]
    * [Custom Object Mapper]
    * [Custom Object Mapper Factory]
<br/><br/>
* **Interceptors**
    * [Introduction][Interceptors Introduction]
    * [Usage][Interceptor Usage]
    * [Configuration][Interceptor Configuration]
    * [Gotchas][Interceptor Gotchas]
<br/><br/>
* **Bean Validation (JSR-303)**
    * [Configuration][Bean Validation Configuration]
    * [POST LOAD Validation]
    * [Validation Group][Validation Group]
    * [Extending validation to others lifecycle events][Extending Validation]
<br/><br/>
* [Multi-Project support]
<br/><br/>
* [Migration From 5.x to 6.x Guide]
* [Migration From 4.x to 5.x Guide]
* [Migration From 3.x to 4.x Guide]
<br/><br/>    
* [FAQs]

[Home]: https://github.com/doanduyhai/Achilles/wiki

[Changelog]: https://github.com/doanduyhai/Achilles/wiki/Changelog

[Why Achilles]: https://github.com/doanduyhai/Achilles/wiki/Why-Achilles

[IDE Configuration]: https://github.com/doanduyhai/Achilles/wiki/IDE-Configuration

[Architecture]: https://github.com/doanduyhai/Achilles/wiki/Architecture

[5 minutes tutorial]: https://github.com/doanduyhai/Achilles/wiki/5-minutes-Tutorial

[Quick Reference]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference

[Advanced Tutorial: KillrChat]: https://github.com/doanduyhai/Achilles/wiki/Advanced-Tutorial:-KillrChat

[Unit Testing]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing
[Test Resource]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#test-resources
[Testing Usage]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#usage
[Native Session]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#native-session

[Script Executor]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#script-executor
[From AchillesTestResource]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#bootstrap-from-achillestestresource
[Standalone Instance]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#standalone-instance
[Script Templates]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#script-templates

[CQL Embedded Cassandra Server]: https://github.com/doanduyhai/Achilles/wiki/CQL-embedded-cassandra-server

[Achilles Versioning]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Versioning

[Configuring Achilles at compile time]: https://github.com/doanduyhai/Achilles/wiki/Compile-Time-Config

[Parameters]: https://github.com/doanduyhai/Achilles/wiki/Configuration-Parameters#parameters
[Configuration]: https://github.com/doanduyhai/Achilles/wiki/Configuration-Parameters#configuration

[Achilles Custom Types]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types

[Achilles Annotations]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Annotations

[Supported Java Types]: https://github.com/doanduyhai/Achilles/wiki/Supported-Java-Types

[Table Mapping]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping
[Common mapping rules]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#common-rules
[Column Mapping Strategy]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#column-mapping-strategy
[Static columns]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#static-columns 
[Entity collection and map support]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#collection-and-map-support
[Enum Type]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#enum-type
[Counter Type]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#counter-type
[UDT Support]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#udt-support
[Tuple Types]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#tuple-types
[Computed Columns]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#computed-columns
[Consistency Level]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#consistency-level
[Clustered Entity]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#clustered-entity
[Composite Partition Key]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#composite-partition-key
[Value-less Entity]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#value-less-entity
[TimeUUID]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#time-uuid
[Secondary Index]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#secondary-index
[Inheritance Mapping]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#inheritance-strategy
[Naming Strategy]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#naming-strategy
[Custom Constructor]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#custom-constructor
[Immutable Entity]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#immutable-entity

[Materialized View Mapping]: https://github.com/doanduyhai/Achilles/wiki/Materialized-View-Mapping
[Functions Mapping]: https://github.com/doanduyhai/Achilles/wiki/Functions-Mapping

[Codec System]: https://github.com/doanduyhai/Achilles/wiki/Codec-System
[Codec definition and usage]: https://github.com/doanduyhai/Achilles/wiki/Codec-System#definition-and-usage
[Codec Declaration And Type]: https://github.com/doanduyhai/Achilles/wiki/Codec-System#codec-declaration-and-type
[Codec Registry]: https://github.com/doanduyhai/Achilles/wiki/Codec-System#codec-registry
[Runtime Codec]: https://github.com/doanduyhai/Achilles/wiki/Codec-System#runtime-codec

[DDL Script Generation]: https://github.com/doanduyhai/Achilles/wiki/DDL-Scripts-Generation

[Schema Generator]: https://github.com/doanduyhai/Achilles/wiki/Schema-Generator

[Statement Logging and Tracing]: https://github.com/doanduyhai/Achilles/wiki/Statements-Logging-and-Tracing
[Dynamic Statement Logging]: https://github.com/doanduyhai/Achilles/wiki/Statements-Logging-and-Tracing#dynamic-statements-logging
[Dynamic Queries Tracing]: https://github.com/doanduyhai/Achilles/wiki/Statements-Logging-and-Tracing#dynamic-queries-tracing

[Generated Classes]: https://github.com/doanduyhai/Achilles/wiki/Generated-Classes

[Thread-safety & State]: https://github.com/doanduyhai/Achilles/wiki/Thread-safety-and-state

[Manager API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API
[CRUD API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#crud
[DSL API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#dsl
[Indexed API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#indexed-queries
[RAW API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#raw-queries
[Indexed Queries]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#indexed-queries    
[SASI]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#sasi    
[DSE Search]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#dse-search
[GROUP BY]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#group-by
[Dynamic Schema Name]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#dynamic-schema-name
[Raw Statement Generation]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#raw-statement-generation
[Other Methods]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#other-methods

[Insert Strategy]: https://github.com/doanduyhai/Achilles/wiki/Insert-Strategy

[Asynchronous Operations]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations
[Asynchronous CRUD]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#asynchronous-crud
[Asynchronous DSL]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#asynchronous-dsl
[Asynchronous Query]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#asynchronous-query
[The Empty enum]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#the-empty-enum
[Exception Handling]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#exception-handling
[Thread Pooling]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#thread-pooling

[Consistency static definition]: https://github.com/doanduyhai/Achilles/wiki/Consistency-Level#static-definition
[Consistency runtime setting]: https://github.com/doanduyhai/Achilles/wiki/Consistency-Level#runtime-setting
[Consistency settings priority]: https://github.com/doanduyhai/Achilles/wiki/Consistency-Level#settings-priority

[Setting consistency at runtime]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-consistency-level-at-runtime
[Setting TTL at runtime]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-ttl-at-runtime
[Setting Timestamp at runtime]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#working-with-timestamp
[Using Lightweight Transaction]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#working-with-lightweight-transaction

[Lightweight Transaction]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction
[LWT for INSERT]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction#lwt-for-insertions
[LWT for DELETE]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction#lwt-for-deletions
[LWT for conditional UPDATE and DELETE]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction#lwt-for-conditional-updates-or-deletions
[LWT result listener]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction#lwt-result-listener
[LWT Serial consistency]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction#lwt-serial-consistency

[Batch Support]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode

[Serialization default configuration]: https://github.com/doanduyhai/Achilles/wiki/JSON-Serialization#default-configuration
[Custom Object Mapper]: https://github.com/doanduyhai/Achilles/wiki/JSON-Serialization#custom-object-mapper
[Custom Object Mapper Factory]: https://github.com/doanduyhai/Achilles/wiki/JSON-Serialization#custom-object-mapper-factory

[Interceptors Introduction]: https://github.com/doanduyhai/Achilles/wiki/Interceptors#introduction
[Interceptor Usage]: https://github.com/doanduyhai/Achilles/wiki/Interceptors#usage
[Interceptor Configuration]: https://github.com/doanduyhai/Achilles/wiki/Interceptors#configuration
[Interceptor Gotchas]: https://github.com/doanduyhai/Achilles/wiki/Interceptors#gotchas

[Bean Validation Configuration]: https://github.com/doanduyhai/Achilles/wiki/Bean-Validation#configuration
[POST LOAD Validation]: https://github.com/doanduyhai/Achilles/wiki/Bean-Validation#post-load-validation
[Validation Group]: https://github.com/doanduyhai/Achilles/wiki/Bean-Validation#validation-group
[Extending Validation]: https://github.com/doanduyhai/Achilles/wiki/Bean-Validation#extending-validation-to-others-lifecycle-events

[Multi-Project support]: https://github.com/doanduyhai/Achilles/wiki/Multi-Project-Support
[Migration From 5.x to 6.x Guide]: https://github.com/doanduyhai/Achilles/wiki/Migration-Guide-5-to-6
[Migration From 4.x to 5.x Guide]: https://github.com/doanduyhai/Achilles/wiki/Migration-Guide-4-to-5
[Migration From 3.x to 4.x Guide]: https://github.com/doanduyhai/Achilles/wiki/Migration-Guide-3-to-4

[FAQs]: https://github.com/doanduyhai/Achilles/wiki/FAQs

