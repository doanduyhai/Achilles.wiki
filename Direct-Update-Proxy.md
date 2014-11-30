## Rationale

One common anti-pattern for update data is:

1. Load the entity using `manager.find()`
2. Update the entity properties by calling the setters
3. Then trigger update with `manager.update()`
 
While perfectly legit in term of correctness, the above approach suffers from the point of view of performance. 
Indeed you need to load the entity prior to making changes. That is the well known **read-before-write** anti-pattern

## Implementation
To circumvent this anti-pattern but still offer an easy way to update properties in a type-safe manner, **Achilles** exposes
the following API:

`T forUpdate(Class<T> entityClass, Object primaryKey)`: 

1. Create a new instance of type T
2. Assign the provided `primaryKey` to this instance
3. Return the **proxified** instance

 
Since the returned instance is a proxy, any call on the setters will be intercepted by **Achilles** and will trigger appropriate
update statement when calling `manager.update()`.

## Limitations

There are few limitations with this API you should take into account:
 
* Call to getters will throw **`UnsupportedOperationException`**
* For changes on List/Set and Map, calling the getter will return an **`UpdateListWrapper`**, **`UpdateSetWrapper`** or **`UpdateMapWrapper`** 
    * those wrappers only implement a subset of all possible operations of the List/Set and Map interfaces
    * call to unsupported methods will throw **`UnsupportedOperationException`**
    * methods that return boolean on the interfaces will always return **true**. 
The main reason is that without reading the real collection or map, it's not possible to return a sensible value
    * methods that return a object on the interfaces will always return **`Optional.absent()`**. 
We could have returned **null** as well but we felt that a Guava **`Optional`** object is cleaner and will avoid subsequent **`NullPointerException`**    
    
      
Below is the matrix of all supported operations for each of the wrappers.

<table border="1">
	<thead>
		<tr>
			<th>Wrapper</th>
			<th>Supported Method</th>
			<th>Returned value</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="9">UpdateListWrapper</td>
			<td>public boolean add(Object element)</td>
			<td>Always <strong>true</strong></td>
		</tr>
		<tr>
			<td>public boolean addAll(Collection<?> elements)</td>
			<td>Always <strong>true</strong></td>
		</tr>
		<tr>
			<td>
			    public void add(int index, Object element)
			    <br/>
			    <em>Only valid for index = 0
                <br/>
                throw <strong>UnsupportedOperationException</strong> otherwise</em>
			</td>
			<td></td>
		</tr>
		<tr>
			<td>
			    public boolean addAll(int index, Collection<?> elements)
			    <br/>
                <em>Only valid for index = 0
                <br/>
                throw <strong>UnsupportedOperationException</strong> otherwise</em>
            </td>
			<td>Always <strong>true</strong></td>
		</tr>
		<tr>
			<td>public void clear()</td>
			<td></td>
		</tr>
		<tr>
			<td>public boolean remove(Object element)</td>
			<td>Always <strong>true</strong></td>
		</tr>
		<tr>
			<td>public boolean removeAll(Collection<?> elements)</td>
			<td>Always <strong>true</strong></td>
		</tr>
		<tr>
			<td>public Object remove(int index)</td>
			<td>Always <strong>Optional.absent()</strong></td>
		</tr>
		<tr>
			<td>public Object set(int index, Object element)</td>
			<td>Always <strong>Optional.absent()</strong></td>
		</tr>
		<tr>
			<td rowspan="5">UpdateSetWrapper</td>
			<td>public boolean add(Object element)</td>
			<td>Always <strong>true</strong></td>
		</tr>
		<tr>
			<td>public boolean addAll(Collection<?> elements)</td>
			<td>Always <strong>true</strong></td>
		</tr>
		<tr>
			<td>public void clear()</td>
			<td></td>
		</tr>
		<tr>
			<td>public boolean remove(Object element)</td>
			<td>Always <strong>true</strong></td>
		</tr>
		<tr>
			<td>public boolean removeAll(Collection<?> elements)</td>
			<td>Always <strong>true</strong></td>
		</tr>
		<tr>
			<td rowspan="4">UpdateMapWrapper</td>
			<td>public void clear()</td>
			<td></td>
		</tr>
		<tr>
			<td>public Object put(Object key, Object element)</td>
			<td>Always <strong>Optional.absent()</strong></td>
		</tr>
		<tr>
			<td>public void putAll(Map<?, ?> map)</td>
			<td></td>
		</tr>
		<tr>
			<td>public Object remove(Object key)</td>
			<td>Always <strong>Optional.absent()</strong></td>
		</tr>	
	</body>
</table>
       
## Examples
       
##### Simple property update
       
```java
   
    User proxy = manager.forUpdate(User.class,10L);
    proxy.setAge(34);
    manager.update(proxy); //Will generate 'UPDATE users SET age = 34 WHERE user_id = 10;'
```

##### List updates  

```java
   
    User proxy = manager.forUpdate(User.class,10L);
   
    // Existing friends list in Cassandra: ["foo", "bar"] 
    List<String> friends = proxy.getFriends(); //Instance of UpdateListWrapper
   
    friends.add(0,"alice"); // -> ["alice", "foo", "bar"] 
    friends.addAll(Arrays.asList("baz", "qux")); // -> ["alice", "foo", "bar", "baz", "qux"] 
    friends.set(1,"test"); // -> ["alice", "foo", "test", "baz", "qux"] because index access still refers to the original list ["foo", "bar"]
   
    manager.update(proxy); //Will generate a batch of UPDATE statements
```

##### Set updates

```java
   
    User proxy = manager.forUpdate(User.class,10L);
   
    // Existing followers set in Cassandra: {"George", "Paul"} 
    Set<String> followers = proxy.getFollowers(); //Instance of UpdateSetWrapper
   
    followers.add("Richard"); // -> {"George", "Paul", "Richard"} 
    followers.addAll(Arrays.asList("Smith")); // -> {"George", "Paul", "Richard", "Smith"} 
    followers.remove("Paul"); // -> {"George", "Richard", "Smith"}
    followers.remove("Smith"); // -> {"George", "Richard"}
   
    manager.update(proxy); //Will generate a batch of UPDATE statements
```


##### Map updates

```java
   
    User proxy = manager.forUpdate(User.class,10L);
   
    // Existing preferences set in Cassandra: {1: "FR", 2: "Paris"} 
    Map<Integer, String> preferences = proxy.getPreferences(); //Instance of UpdateMapWrapper
   
    preferences.put(1, "France"); // -> {1: "France", 2: "Paris"} 
    preferences.put(3, "Rue de la paix"); // -> {1: "France", 2: "Paris", 3: "Rue de la paix"} 
    preferences.remove(1); // -> {2: "Paris", 3: "Rue de la paix"} 
    
   
    manager.update(proxy); //Will generate a batch of UPDATE statements
```