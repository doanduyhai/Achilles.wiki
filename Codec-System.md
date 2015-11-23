Sometimes it is useful to be able to transform a Java type into a native Java type supported by Cassandra. 
An example could be to convert **Joda** `DateTime` into `java.util.Date`.

 To support such usage, **Achilles** lets you define your own transformation using **[@Codec]** on each field of your entity.
 
 The definition of the **`@Codec`** annotation is:
 
```java

    public @interface Codec {
    
        /**
         * Codec Implementation class. The provided Codec class should implement the {@link info.archinnov.achilles.type.codec.Codec} interface.
         */
        Class<? extends info.archinnov.achilles.type.codec.Codec> value();
    }
        
```

To define a type transformer, you need to provide a codec class. Your codec class should implement the **[Codec]** interface.

 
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
    @Codec(LongToString.class)
    private Long longToString;
```

<br/>
Example of <strong>List&lt;Long&gt;</strong> to <strong>List&lt;String&gt;</strong> transformation

```java

    @Column
    private List<@Codec(LongToString.class) Long> listOfLong;

```

<br/>
Example of <strong>Set&lt;Long&gt;</strong> to <strong>Set&lt;String&gt;</strong> transformation

```java
    
    @Column
    private Set<@Codec(LongToString.class) Long> setOfLong;

```

<br/>
Example of key Map transformation: <strong>Map&lt;Long,Double&gt;</strong> to <strong>Map&lt;String,Double&gt;</strong>

```java

    @Column
    private Map<@Codec(LongToString.class) Long, Double> mapKeyTransformation;

```

<br/>
Example of value Map transformation: <strong>Map&lt;Integer,Long&gt;</strong> to <strong>Map&lt;Integer,String&gt;</strong>

```java

    @Column
    private Map<Integer,@Codec(LongToString.class) Long> mapValueTransformation;
```

 You can also set the `@Codec` annotation on the target class. Example:
 
```java
 
    // Codec definition
    public class BeanToStringCodec implements Codec<MyBean, String> {
    
        @Override
        public Class<MyBean> sourceType() { return MyBean.class };

        @Override
        public Class<String> targetType() { return String.class };

        @Override
        public String encode(MyBean fromJava) throws AchillesTranscodingException {...};

        @Override
        public MyBean decode(String fromCassandra) throws AchillesTranscodingException {...};    
    }
    
    
    // Custom bean with @Codec annotation
    @Codec(BeanToStringCodec.class)
    public class MyBean {
    
        ...
    }    
 
    //Usage
    
    @Entity
    public class MyEntity {
    
        ...
        
        @Column
        private MyBean myBean; //No need to add @Codec because already defined on class MyBean
    }
``` 
 
 
[@Codec]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Annotations#codec
[Codec]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#codec 
