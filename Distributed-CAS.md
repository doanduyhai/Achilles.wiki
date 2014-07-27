**Achilles** offers a complete support for the new distributed CAS features (aka _Lightweight Transaction_) of **Cassandra 2.0** using the **[Options API]**

### CAS for insertions

To insert an entity if it does not exist (the famous _IF NOT EXISTS_ clause in **CQL3**), you can use **`OptionsBuilder.ifNotExists()`** as shown below

```java
 manager.insert(new MyEntity(...), OptionsBuilder.ifNotExist());
```

### CAS for conditional updates

For conditional CAS updates, you can inject as many **[CASCondition]** as needed using the **`OptionsBuilder.ifConditions()`** API. 

```java
@Entity(table = "user")
public class UserEntity {
	@Id
	private Long id;

	@Column
	private String login;

	@Column
	private String name;
}

... 

manager.update(user, OptionsBuilder.
		ifConditions(Arrays.asList(
			new CASCondition("login","jdoe"),
			new CASCondition("id",10L))));
```

> Please note that for now only equality comparison is allowed in **Cassandra** for CAS conditions. Should that change in the future, **Achilles** will be updated to support new types of comparison


### CAS Result Listener

To have tighter control on CAS updates or inserts, **Achilles** lets you inject a listener for CAS operations result. Again the **`OptionsBuilder.casResultListener()`** API comes to the rescue.

```java

CASResultListener casListener = new CASResultListener() {

	public void onCASSuccess() {
		// Do something on success
	}

	public void onCASError(CASResult casResult) {
	
		//Get type of CAS operation that fails
		CASResult.Operation operation = casResult.operation();
		
		// Print out current values
		TypedMap currentValues = casResult.currentValues(); 
		for(Entry<String,Object> entry: currentValues.entrySet()) {
			System.out.println(String.format("%s = %s",entry.getKey(), entry.getValue()));			
		}
	}
};

manager.update(user, OptionsBuilder.
		ifConditions(Arrays.asList(
			new CASCondition("login","jdoe")))
		.casResultListener(casListener));
```

Let's take a concrete example. Suppose you have inserted in the `user` table the following data:

```sql
INSERT INTO user(id,login,name) VALUES(10,'johndoe','John DOE');
```

Now you try to update with `new CASCondition("login","jdoe")`

```sql
UPDATE user SET name = 'Johnny DOE' WHERE id=10 IF login='jdoe';

 [applied] | login
-----------+-------
     False |  johndoe
```

Had you registered a **[CASResultListener]**, the returned **[TypedMap]** of **`CASResult.currentValues()`** would contain:

* key: "[applied]", value: false (boolean)
* key: "login", value: "johndoe" (String)



Remark: it is not possible to register more than one listener but it is very easy to create a listener composite to call a list of ordered listeners yourself:

```java
public class CASResultListenerComposite implements CASResultListener {

  private final List<CASResultListener> listeners = new LinkedList<>();
  
  public CASResultListenerComposite(CASResultListener...listeners) {
    this.listeners = Arrays.asList(listeners);  
  }
             
  public void onCASSuccess() {
    for(CASResultListener listener:listeners) {
      listener.onCASSuccess();
    }
  }
 
  public void onCASError(CASResult casResult) {
    for(CASResultListener listener:listeners) {
      listener.onCASError(casResult);
    }  
  }
}             	
```

<br/>
### CAS Serial Consistency

To use **LOCAL_SERIAL** consistency in a multi-datacenter infrastructure instead of the **SERIAL** consistency for **CAS** operations, you can call
`casLocalSerial()` on the `OptionsBuilder`
  
```java

manager.update(user, OptionsBuilder.
		ifConditions(Arrays.asList(
			new CASCondition("login","jdoe")))
		.casLocalSerial());
		  
```  
 


[Options API]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#options
[CASCondition]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#cascondition
[CASResultListener]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#casresultlistener
[TypedMap]: https://github.com/doanduyhai/Achilles/wiki/Achilles-Custom-Types#typedmap
