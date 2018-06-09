
When using **Achilles** you should be aware of the fact that the framework is invoked at **compile time** and at **runtime**.
 
At **compile time** **Achilles** will parse your source code to generate additional source code. To configure **Achilles** at compile time, you can use the **`@CompileTimeConfig`** annotation on a class or an interface

The interface/class can (and should) be **empty**. What interests us here is the attributes set on the annotation

```java

    @CompileTimeConfig(cassandraVersion = CassandraVersion.CASSANDRA_3_0_X, 
                        columnMappingStrategy = ColumnMappingStrategy.IMPLICIT,
                        namingStrategy = NamingStrategy.SNAKE_CASE,
                        insertStrategy = InsertStrategy.ALL_FIELDS,
                        projectName = "Project1" 
    public interface AchillesCompileTimeConfig {
    
    }
```

What you can specify as configuration at compile time are:

* the cassandra version. Default = **CassandraVersion.CASSANDRA_3_0_X**
* the **[column mapping strategy]**. Default = **ColumnMappingStrategy.EXPLICIT**
* the **[naming strategy]**. Default = **NamingStrategy.LOWER_CASE**
* the **[insert strategy]**. Default = **InsertStrategy.ALL_FIELDS**
* the project name. Default = ""

Please refer to the appropriate section for each of those parameters.

Specifying the **Cassandra** version will help **Achilles** unlock and generate new features that are only supported by this version and after. 

For example, materialized views are not available before **CassandraVersion.CASSANDRA_3_0_X**

Below is the Cassandra version feature matrix:

<table border="1">
    <thead>
        <tr>
            <th>Cassandra version</th>
            <th>Supported features</th>
            <th>Related JIRA(s)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>2.1.X</td>
            <td>All existing features</td>
            <td>N/A</td>
        </tr>
        <tr>
            <td>2.2.X</td>
            <td>
                <ul>
                    <li>JSON Syntax</li>
                    <li>User Defined Functions</li>
                    <li>User Defined Aggregates</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>CASSANDRA-7970</li>
                    <li>CASSANDRA-7395, CASSANDRA-7526, CASSANDRA-7562, CASSANDRA-7740, CASSANDRA-7781, CASSANDRA-7929,
                           CASSANDRA-7924, CASSANDRA-7812, CASSANDRA-8063, CASSANDRA-7813, CASSANDRA-7708</li>
                    <li>CASSANDRA-8053</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>3.0.X</td>
            <td>
                <ul>
                    <li>Materialized Views</li>
                    <li>Support for IN restrictions on any partition key component or clustering key
                         as well as support for EQ and IN multicolumn restrictions has been added to
                         UPDATE and DELETE statement
                    </li>
                    <li>Support for single-column and multi-column slice restrictions 
                    (>, >=, <= and <) has been added to DELETE statements
                    </li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>CASSANDRA-6477</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>3.1</td>
            <td>Nothing</td>
            <td>N/A</td>
        </tr>
        <tr>
            <td>3.2</td>
            <td>Add support for type casting in selection clause</td>
            <td>CASSANDRA-10310</td>
        </tr>
        <tr>
            <td>3.6</td>
            <td>
                <ul>
                    <li>Allow per-partition LIMIT clause in CQL</li>
                    <li>Support for non-frozen user-defined types, updating individual fields of user-defined types</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>CASSANDRA-7017</li>
                    <li>CASSANDRA-7423</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>3.7</td>
            <td>
                <ul>
                    <li>Full support for <strong>stable</strong> SASI index</li>
                </ul>
            </td>
            <td>
                <ul>
                    <li>CASSANDRA-10661</li>
                    <li>CASSANDRA-11130</li>
                    <li>CASSANDRA-11136</li>
                    <li>CASSANDRA-11159</li>
                    <li>CASSANDRA-11169</li>
                    <li>CASSANDRA-11183</li>
                    <li>CASSANDRA-11434</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>DSE 4.8.X</td>
            <td>
                <ul>
                    <li>Full support for <strong>DSE Search</strong></li>
                </ul>
            </td>
            <td>N/A</td>
        </tr>
        <tr>
            <td>DSE 5.0.X</td>
            <td>
                <ul>
                    <li>Full support for <strong>DSE Search</strong></li>
                </ul>
            </td>
            <td>N/A</td>
        </tr>                
    </tbody>
</table>

And below is the impact of each new feature on **Achilles**-generated code:

<table border="1">
    <thead>
        <tr>
            <td>Cassandra Feature</td>
            <td>Achilles generated code</td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>JSON Syntax</td>
            <td>
                <ul>
                    <li>manager.crud().insertJson(String json)</li>
                    <li>manager.dsl().....where().xxx().Eq_FromJSON()</li>
                    <li>manager.dsl().select().allColumnsAsJSON_FromBaseTable().....where()......getJSON()</li>
                    <li>manager.dsl().update().....xxx().Set_FromJSON()</li>
                    <li>manager.dsl().update().....if_xxx().Eq_FromJSON()</li>
                    <li>manager.dsl().delete().....if_xxx().Eq_FromJSON()</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>User Defined Function/User Defined Aggregates</td>
            <td>
                <ul>
                    <li>@FunctionRegistry is allowed</li>
                    <li><em>info.archinnov.achilles.generated.function.FunctionsRegistry</em> generated class</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Materialized Views</td>
            <td>
                <ul>
                    <li>@MaterializedView is allowed</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Support for IN restrictions on clustering columns for UPDATE/DELETE</td>
            <td>
                <ul>
                    <li>manager.dsl().update()...where()....xxx().IN(...)</li>
                    <li>manager.dsl().delete()...where()....xxx().IN(...)</li>
                </ul>
            </td>
        </tr>                
        <tr>
            <td>Support for multi-column slice restrictions (>, >=, <= and <) for DELETE</td>
            <td>
                <ul>
                    <li>manager.dsl().delete()...where()....xxx().Gt(...)</li>
                    <li>manager.dsl().delete()...where()....xxx().Gt_And_Lt(...)</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Support for type casting in selection clause</td>
            <td>
                <ul>
                    <li>manager.dsl().select().function(SystemFunctions.castAsxxx()...)</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Support for PER PARTITION LIMIT</td>
            <td>
                <ul>
                    <li>manager.dsl().select()....perPartitionLimit(xxx)</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>
                Support for non-frozen user-defined types, updating individual fields of user-defined types
                <br/>
                <strong>Remark: collections inside non-frozen UDT MUST be set as frozen</strong>
            </td>
            <td>
                <ul>
                    <li>manager.dsl().update().fromBaseTable().userUDT().firstname.Set(...)</li>
                    <li>manager.dsl().update().fromBaseTable().userUDT().lastname.Set(...)</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>
                Support for SASI index/DSE Search (on text/ascii columns):
            </td>
            <td>
                SASI:
                <br/>
                <ul>
                    <li>manager.indexed().select()..where().indexed_firstname().StartWith(String prefix)</li>
                    <li>manager.indexed().select()..where().indexed_firstname().EndWith(String suffix)</li>
                    <li>manager.indexed().select()..where().indexed_firstname().Contain(String substring)</li>
                </ul>
                DSE Search:
                <br/>
                <ul>
                    <li>manager.indexed().select()..where().search_on_firstname().StartWith(String prefix)</li>
                    <li>manager.indexed().select()..where().search_on_firstname().EndWith(String suffix)</li>
                    <li>manager.indexed().select()..where().search_on_firstname().Contain(String substring)</li>
                    <li>manager.indexed().select()..where().search_on_firstname().rawPredicate(String rawSolrPredicate)</li>
                    <li>manager.indexed().select()..where().rawSolrQuery(String rawSolrQueryString)</li>
                </ul>
            </td>
        </tr>                        
    </tbody>
</table>

Last but not least, the **`projectName()`** attribute is crucial for those who are using **Achilles** for multiple projects.

For more details see **[Multi-Project support]**

[column mapping strategy]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#column-mapping-strategy
[naming strategy]: https://github.com/doanduyhai/Achilles/wiki/Table-Mapping#naming-strategy
[insert strategy]: https://github.com/doanduyhai/Achilles/wiki/Insert-Strategy
[Multi-Project support]: https://github.com/doanduyhai/Achilles/wiki/Multi-Project-Support

