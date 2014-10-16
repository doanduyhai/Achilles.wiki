Sometimes it is useful to be able to transform a Java type into a native Java type supported by Cassandra. 
An example could be to convert **Joda** `DateTime` into `java.util.Date`.

 To support such usage, **Achilles** lets you define your own transformation using the **`@TypeTransformer`** on each field of your entity.
 
 The definition of the **`@TypeTransformer`** annotation is:
 
```java
 public @interface TypeTransformer {
 
    Class<?> keyCodecClass() default IdentityCodec.class;
    
    Class<?> valueCodecClass() default IdentityCodec.class;
 }
```

To define a type transformer, you need to provide a codec class. Your codec class should implement the **[Codec]** interface.
Please notice the difference we make between _key_ and _value_ codec.

For simple types, you should use the `valueCodecClass` attribute.  
For **list** and **set** types, use the `valueCodecClass` attribute to transform the value type of your list and set.
For **map**, the situation is more involved and we need to distinguish between _map key type_ and _map value type_ transformation, thus the need to
define a separate `keyCodecClass` attribute on the annotation.
<br/>

> Both attributes default to an IdentityCodec, which is a fall-through implementation. 
Defining the `valueCodecClass` is mandatory for simple, list and set types.
Defining either `keyCodecClass` or `valueCodecClass` is mandatory for map types.
**Achilles** will raise an **AchillesBeanMappingException** if you did not comply to those rules
 
Example:

<br/>
Let's consider the following codec transforming a <strong>Long</strong> to a <strong>String</strong>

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
Example of <strong>simple Long</strong> type to <strong>String</strong> type transformation

```java

    @Column
    @TypeTransformer(valueCodecClass = LongToString.class)
    private Long longToString;
```

<br/>
Example of <strong>List&lt;Long&gt;</strong> to <strong>List&lt;String&gt;</strong> transformation

```java

    @Column
    @TypeTransformer(valueCodecClass = LongToString.class)
    private List<Long> listOfLong;

```

<br/>
Example of <strong>Set&lt;Long&gt;</strong> to <strong>Set&lt;String&gt;</strong> transformation

```java
    
    @Column
    @TypeTransformer(valueCodecClass = LongToString.class)
    private Set<Long> setOfLong;

```

<br/>
Example of key Map transformation: <strong>Map&lt;Long,Double&gt;</strong> to <strong>Map&lt;String,Double&gt;</strong>

```java

    @Column
    @TypeTransformer(keyCodecClass = LongToString.class)
    private Map<Long,Double> mapKeyTransformation;

```

<br/>
Example of value Map transformation: <strong>Map&lt;Integer,Long&gt;</strong> to <strong>Map&lt;Integer,String&gt;</strong>

```java

    @Column
    @TypeTransformer(valueCodecClass = LongToString.class)
    private Map<Integer,Long> mapValueTransformation;
```
 
[Codec]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#codec 
