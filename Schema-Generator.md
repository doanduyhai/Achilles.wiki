**Achilles** provides a command-line schema generator as well as an class to generate CQL schema script.

## Usage

### Command-line

 First you need to compile your entity classes with **Achilles** and generate a **.jar** file. Then retrieve the
**achilles-schema-generator-<version>-shaded.jar** file from your Maven repository.
 
In a shell, type:
 
```sh
 
    java -cp <jar_containing_your_entity_classes>:achilles-schema-generator-<version>-shaded.jar info.archinnov.achilles.schema.SchemaGenerator -target <target_cql_script> -keyspace <keyspace_name> 

``` 

The generator will scan your **&lt;jar_containing_your_entity_classes&gt;** file for the generated meta classes and
generate the CQL schema into the **&lt;target_cql_script&gt;** file using the provided **&lt;keyspace_name&gt;**.

> Please note that if the keyspace name is defined statically on the entity using **`@Entity`**, it will override
the given **&lt;keyspace_name&gt;**

### As a jar dependency

 You can also use the **`SchemaGenerator`** in a project by pulling the Maven dependency 

```xml
   
    <dependency>
        <groupId>info.archinnov</groupId>
        <artifactId>achilles-schema-generator</artifactId>
        <version>${achilles.version}</version>
    </depepdency>
    
```

Usage:
 
```java

    // Create a schema String
    String cqlSchema = SchemaGenerator.builder()
        .withKeyspace("default_keyspace_name")
        .generateCustomTypes(true) //default = true 
        .generateIndices(true) //default = true
        .generate();
        
    
    /**
     * 
     * Generate to an instance of java.lang.Appendable
     *
     */    
    SchemaGenerator.builder()
        .withKeyspace("default_keyspace_name")
        .generateCustomTypes(true) //default = true 
        .generateIndices(true) //default = true
        .generateTo(appendable);
         
    /**
     * 
     * Generate to an instance of java.io.File
     *
     */    
    SchemaGenerator.builder()
        .withKeyspace("default_keyspace_name")
        .generateCustomTypes(true) //default = true 
        .generateIndices(true) //default = true
        .generateTo(file);
                 
    /**
     * 
     * Generate to an instance of java.nio.file.Path
     *
     */    
    SchemaGenerator.builder()
        .withKeyspace("default_keyspace_name")
        .generateCustomTypes(true) //default = true 
        .generateIndices(true) //default = true
        .generateTo(path);   
                         
``` 