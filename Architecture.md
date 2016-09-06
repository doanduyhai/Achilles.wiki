![Module Dependency](https://raw.github.com/wiki/doanduyhai/Achilles/assets/Module_Dependency.png)

 Above is a diagram showing all **Achilles** module dependencies:

 1. **Achilles Model**: module containing only annotation and custom types. This module is depending on the _Java Driver Core_
 2. **Achilles Common**: module containing some common classes.
 2. **Achilles Core**: core module containing the framework code plus the source code for code generation. It depends on the _Achilles Common_ module 
 3. **Achilles Embedded**: module to start an embedded **Cassandra** server and bootstrap **Achilles**. It depends of course on the _Achilles Common_ module and _Cassandra_ jars
 4. **Achilles JUnit**: module providing JUnit rule to bootstrap an embedded **Cassandra** for testing. It depends on the _Achilles Embedded_ and _Achilles Core_ modules
 5. **Achilles Schema Generator**: stand alone module used to generate CQL schema as executable jar, to be executed in a command line. It depends on _Achilles Core_
 5. **Integration Test 2-1, 2-2, 3-0, ...**: private module containing all **Achilles** integration tests for each Cassandra version
 6. **Documentation**: module containing a zip of all version documentation (in PDF and HTML formats). This module is a stand-alone
