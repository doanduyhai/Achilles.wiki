[**Home**][Home]

* [Changelog]

* [Why Achilles ?][Why Achilles]

* [Architecture]

* [5 minutes tutorial]

* [Quick Reference]

* [Advanced Tutorial: Twitter Demo]

* [Unit Testing]
    * [Test Resource]
    * [Testing Usage]
    * [Native Session]
    * [Script Executor]

* [CQL Embedded Cassandra Server]

* [Achilles Versioning]

* **Bootstraping Achilles**
    * **Configuration Parameters** 
        * [Parameters]
        * [Configuration]
    <br/><br/>
    * **Spring Integration**
        * [XML Config]
        * [Java Config]
<br/><br/>
* **[Achilles Custom Types]**
<br/><br/>
* **Entity Mapping** 
    * [Achilles Annotations]
    * [Entity Mapping]
        * [Common rules][Common mapping rules]
        * [Static columns]
        * [Collection & Map support][Entity collection and map support] 
        * [Enum Type]
        * [Counter Type]
        * [Consistency Level]
        * [Clustered Entity]
        * [Composite Partition Key]
        * [Value-less Entity]
        * [TimeUUID]
        * [Secondary Index]
        * [Inheritance Mapping]
        * [Naming Strategy]        

    * [Type Transformer]
    * [Dynamic Schema Update]
<br/><br/>
* **[Schema Builder]**
<br/><br/>    
* [DDL Script Generation]
* [Statement Logging and Tracing]    
    * [Dynamic Statement Logging]
    * [Dynamic Queries Tracing] 
<br/><br/>
* **Persistence Manager**
    * [Thread-safety & State]
    * [Operations]
    * [Insert Strategy]	
    * [Collection & Map support]
    * [Direct Update Proxy]
    * [Dirty Checking]
<br/><br/>
* **[Asynchronous Operations]**    
    * [AsyncManager API]
    * [AsyncSliceQueryBuilder API]
    * [AsyncTypedQuery API]
    * [AsyncNativeQuery API]
    * [AsyncBatch API]
    * [Custom Future Classes]
    * [Thread Pooling]
<br/><br/>
* **Queries**
    * [Slice Query]
        * [Presentation][Slice query presentation]
        * [API][Slice query API]
        * [Clustering components validation rules]
        * [Clustering components ordering rules]
        * [Known limitations][Slice query known limitations]
    * [Native Query]
        * [Usage][Native query usage]
        * [CQL Functions Mapping]
    * [Typed Query]
        * [Normal][Normal typed query]
        * [Proxified][Proxified typed query]
    * [Indexed Query]
<br/><br/>
* **Counters**
    * [API][Counter API]
    * [Implementation][Counter Implementation]
    * [Lazy Loading And Delayed Flushing][Counter Flushing]
    * [Static counters]
    * [Technical limitations][Counter technical limitations]
<br/><br/>
* **Consistency Level**
    * [Static definition][Consistency static definition]
    * [Runtime setting][Consistency runtime setting]
    * [Settings priority][Consistency settings priority]
<br/><br/>
* **Cassandra Options at runtime**
    * [Setting consistency at runtime]
    * [Setting TTL on entity]
    * [Setting TTL on field]
    * [Setting Timestamp on entity]
    * [Setting Timestamp on field]
    * [Setting Lightweight Transaction options]
    * [Setting multiple options]
<br/><br/>
* **[Lightweight Transaction]** (LWT)
    * [LWT for insert]
    * [LWT for conditional updates and deletions]
    * [LWT result listener]
    * [LWT Serial consistency]
<br/><br/>
* **Batch Mode**
    * [Batch mutations]
    * [Implementation details][Batch implementation details]
    * [Usage][Batch usage]
    * [Exception & recovery][Batch exception and recovery]
    * [Batch consistency level]
    * [Durability][Batch durability]
    * [Statements Ordering]
<br/><br/>
* **Working with proxified entities**
    * [Removing Proxy]
    * [Forced initialization]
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
    * [Validation Group][Validation Group]
    * [Extending validation to others lifecycle events][Extending Validation]
<br/><br/>
* **[Support for OSGI]**
<br/><br/>    
* [FAQs]

[Home]: https://github.com/doanduyhai/Achilles/wiki

[Changelog]: https://github.com/doanduyhai/Achilles/wiki/Changelog

[Why Achilles]: https://github.com/doanduyhai/Achilles/wiki/Why-Achilles

[Architecture]: https://github.com/doanduyhai/Achilles/wiki/Architecture

[5 minutes tutorial]: https://github.com/doanduyhai/Achilles/wiki/5-minutes-Tutorial

[Quick Reference]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference

[Advanced Tutorial: Twitter Demo]: https://github.com/doanduyhai/Achilles/wiki/Advanced-Tutorial:-Twitter-Demo

[Unit Testing]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing
[Test Resource]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#test-resources
[Testing Usage]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#usage
[Native Session]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#native-session
[Script Executor]: https://github.com/doanduyhai/Achilles/wiki/Unit-testing#script-executor

[CQL Embedded Cassandra Server]: https://github.com/doanduyhai/Achilles/wiki/CQL-embedded-cassandra-server

[Achilles Versioning]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Versioning

[Parameters]: https://github.com/doanduyhai/Achilles/wiki/Configuration-Parameters#parameters
[Configuration]: https://github.com/doanduyhai/Achilles/wiki/Configuration-Parameters#configuration

[XML Config]: https://github.com/doanduyhai/Achilles/wiki/Spring-Integration#xml-config
[Java Config]: https://github.com/doanduyhai/Achilles/wiki/Spring-Integration#java-config

[Achilles Annotations]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Annotations
[Achilles Custom Types]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types

[Entity Mapping]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping
[Common mapping rules]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#common-rules
[Static columns]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#static-columns 
[Entity collection and map support]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#collection-and-map-support
[Enum Type]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#enum-type
[Counter Type]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#counter-type
[Consistency Level]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#consistency-level
[Clustered Entity]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#clustered-entity
[Composite Partition Key]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#composite-partition-key
[Value-less Entity]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#value-less-entity
[TimeUUID]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#time-uuid
[Secondary Index]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#secondary-index
[Inheritance Mapping]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#inheritance-strategy
[Naming Strategy]: https://github.com/doanduyhai/Achilles/wiki/Entity-Mapping#naming-strategy

[DDL Script Generation]: https://github.com/doanduyhai/Achilles/wiki/DDL-Scripts-Generation
[Type Transformer]: https://github.com/doanduyhai/Achilles/wiki/Type-Transformer
[Dynamic Schema Update]: https://github.com/doanduyhai/Achilles/wiki/Dynamic-Schema-Update

[Statement Logging and Tracing]: https://github.com/doanduyhai/Achilles/wiki/Statements-Logging-and-Tracing
[Dynamic Statement Logging]: https://github.com/doanduyhai/Achilles/wiki/Statements-Logging-and-Tracing#dynamic-statements-logging
[Dynamic Queries Tracing]: https://github.com/doanduyhai/Achilles/wiki/Statements-Logging-and-Tracing#dynamic-queries-tracing

[Schema Builder]: https://github.com/doanduyhai/Achilles/wiki/SchemaBuilder

[Thread-safety & State]: https://github.com/doanduyhai/Achilles/wiki/Thread-safety-and-state

[Operations]: https://github.com/doanduyhai/Achilles/wiki/Persistence-Manager-Operations
[Insert Strategy]: https://github.com/doanduyhai/Achilles/wiki/Insert-Strategy
[Collection & Map support]: https://github.com/doanduyhai/Achilles/wiki/Collections-and-Map-Support
[Direct Update Proxy]: https://github.com/doanduyhai/Achilles/wiki/Direct-Update-Proxy
[Dirty Checking]: https://github.com/doanduyhai/Achilles/wiki/Dirty-Checking

[Asynchronous Operations]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations
[AsyncManager API]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#asyncmanager-api
[AsyncSliceQueryBuilder API]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#asyncslicequerybuilder-api
[AsyncTypedQuery API]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#asynctypedqueryt-api
[AsyncNativeQuery API]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#asyncnativequery-api
[AsyncBatch API]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#asyncbatch-api
[Custom Future Classes]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#custom-future-classes
[Thread Pooling]: https://github.com/doanduyhai/Achilles/wiki/Asynchronous-Operations#thread-pooling

[Slice Query]: https://github.com/doanduyhai/Achilles/wiki/Queries#slice-query
[Slice query presentation]: https://github.com/doanduyhai/Achilles/wiki/Queries#presentation
[Slice query API]: https://github.com/doanduyhai/Achilles/wiki/Queries#api
[Clustering components validation rules]: https://github.com/doanduyhai/Achilles/wiki/Queries#clustering-components-validation-rules
[Clustering components ordering rules]: https://github.com/doanduyhai/Achilles/wiki/Queries#clustering-components-ordering-rules
[Slice query known limitations]: https://github.com/doanduyhai/Achilles/wiki/Queries#known-limitations

[Native Query]: https://github.com/doanduyhai/Achilles/wiki/Queries#native-query
[Native query usage]: https://github.com/doanduyhai/Achilles/wiki/Queries#usage
[CQL Functions Mapping]: https://github.com/doanduyhai/Achilles/wiki/Queries#mapping-of-cql-functions

[Typed Query]: https://github.com/doanduyhai/Achilles/wiki/Queries#typed-query
[Normal typed query]: https://github.com/doanduyhai/Achilles/wiki/Queries#normal-typed-query
[Proxified typed query]: https://github.com/doanduyhai/Achilles/wiki/Queries#proxified-typed-query

[Indexed Query]: https://github.com/doanduyhai/Achilles/wiki/Queries#indexed-query

[Counter API]: https://github.com/doanduyhai/Achilles/wiki/Counters#api
[Counter implementation]: https://github.com/doanduyhai/Achilles/wiki/Counters#implementation
[Counter Flushing]: https://github.com/doanduyhai/Achilles/wiki/Counters#delayed-flushing
[Static counters]: https://github.com/doanduyhai/Achilles/wiki/Counters#static-counters 
[Counter technical limitations]: https://github.com/doanduyhai/Achilles/wiki/Counters#technical-limitation

[Consistency static definition]: https://github.com/doanduyhai/Achilles/wiki/Consistency-Level#static-definition
[Consistency runtime setting]: https://github.com/doanduyhai/Achilles/wiki/Consistency-Level#runtime-setting
[Consistency settings priority]: https://github.com/doanduyhai/Achilles/wiki/Consistency-Level#settings-priority

[Setting consistency at runtime]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-consistency-level-at-runtime
[Setting TTL on entity]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-ttl-on-an-entity
[Setting TTL on field]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-ttl-on-individual-field
[Setting Timestamp on entity]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-timestamp-on-an-entity
[Setting Timestamp on field]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-timestamp-on-individual-field
[Setting Lightweight Transaction options]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#working-with-lightweight-transaction-lwt
[Setting multiple options]: https://github.com/doanduyhai/Achilles/wiki/Quick-Reference#setting-multiple-options

[Lightweight Transaction]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction
[LWT for insert]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction#lwt-for-insertions
[LWT for conditional updates and deletions]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction#lwt-for-conditional-updates-or-deletions
[LWT result listener]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction#lwt-result-listener
[LWT Serial consistency]: https://github.com/doanduyhai/Achilles/wiki/Lightweight-Transaction#lwt-serial-consistency

[Batch mutations]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode#batch-mutations
[Batch implementation details]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode#implementation-details
[Batch usage]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode#usage
[Batch exception and recovery]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode#exception-and-recovery
[Batch consistency level]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode#batch-consistency-level
[Batch durability]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode#eventual-durability
[Statements Ordering]: https://github.com/doanduyhai/Achilles/wiki/Batch-Mode#statements-ordering

[Removing Proxy]: https://github.com/doanduyhai/Achilles/wiki/Working-with-proxified-entities#removing-proxy
[Forced initialization]: https://github.com/doanduyhai/Achilles/wiki/Working-with-proxified-entities#forced-initialization

[Serialization default configuration]: https://github.com/doanduyhai/Achilles/wiki/JSON-Serialization#default-configuration
[Custom Object Mapper]: https://github.com/doanduyhai/Achilles/wiki/JSON-Serialization#custom-object-mapper
[Custom Object Mapper Factory]: https://github.com/doanduyhai/Achilles/wiki/JSON-Serialization#custom-object-mapper-factory

[Interceptors Introduction]: https://github.com/doanduyhai/Achilles/wiki/Interceptors#introduction
[Interceptor Usage]: https://github.com/doanduyhai/Achilles/wiki/Interceptors#usage
[Interceptor Configuration]: https://github.com/doanduyhai/Achilles/wiki/Interceptors#configuration
[Interceptor Gotchas]: https://github.com/doanduyhai/Achilles/wiki/Interceptors#gotchas

[Bean Validation Configuration]: https://github.com/doanduyhai/Achilles/wiki/Bean-Validation#configuration
[Validation Group]: https://github.com/doanduyhai/Achilles/wiki/Bean-Validation#validation-group
[Extending Validation]: https://github.com/doanduyhai/Achilles/wiki/Bean-Validation#extending-validation-to-others-lifecycle-events

[Support for OSGI]: https://github.com/doanduyhai/Achilles/wiki/OSGI-Support

[FAQs]: https://github.com/doanduyhai/Achilles/wiki/FAQs

