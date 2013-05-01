### Bootstrap #

 First of all you need to initialize the **ThriftEntityManagerFactory**.
```java
	Map<String,Object> configMap = new HashMap<String,Object>();
	
	configMap.put("achilles.entity.packages","my.package1,my.package2");
	configMap.put("achilles.cassandra.host","localhost:9160");
	configMap.put("achilles.cassandra.cluster.name","Test Cluster");
	configMap.put("achilles.cassandra.keyspace.name","Test Keyspace");
	configMap.put("achilles.ddl.force.column.family.creation",true);

	ThriftEntityManagerFactory entityManagerFactory = new ThriftEntityManagerFactoryImpl(configMap);
```
 

 The *"achilles.ddl.force.column.family.creation"* parameter instructs **Achilles** to force the column families creation if they do not exist or not. This flag should be set to **true** most of the time because **Achilles** creates its own column family structure for persistence and it is very unlikely that your existing column families  are compatible with **Achilles** structure (but it can be in some cases, check [DDL scripts generation][DDL scripts generation])

 For **Spring** users:
```xml
<bean id="entityManagerFactory" class="fr.doan.achilles.entity.factory.ThriftEntityManagerFactoryImpl">
 	<constructor-arg>
 		<map>
 			<entry key="achilles.entity.packages" value="my.package1,my.package2"/>
 			<entry key="achilles.cassandra.host" value="localhost:9160"/>
 			<entry key="achilles.cassandra.cluster.name" value="Test Cluster"/>
 			<entry key="achilles.cassandra.keyspace.name" value="Test Keyspace"/>
 			<entry key="achilles.ddl.force.column.family.creation">
 				<value type="java.lang.Boolean">true</value>
 			</entry>
		</map>
	</constructor-arg>		
</bean>
```
 There is also a Gist showing how to create a simple FactoryBean for Achilles ThriftEntityManager
 here: https://gist.github.com/doanduyhai/5008510
 
### Bean Mapping #

 Let's create an **User** bean in JPA style
```java
import javax.persistence.Column;
import javax.persistence.Id;
import javax.persistence.Table;
import org.achilles.annotations.Lazy;
 
@Entity 
@Table(name="users_column_family")
public class User implements Serializable
{
	private static final long serialVersionUID = 1L;

	@Id
	private Long id;

	@Column
	private String firstname;

	@Column
	private String lastname;
		
	@Column(name="age_in_year")
	private Integer age;
		
	@Column
	private Biography bio;
		
	@Lazy
	@Column
	private List<String> favoriteTags;
		
	@Column
	private Map<Integer,String> preferences;
		
	// Getters and setters ...
}

public class Biography implements Serializable
{
	private static final long serialVersionUID = 1L;
	private String birthPlace;
	private List<String> diplomas;
	private String description; 
	
	//Getters and Setters
}
```
 All fields are eagerly fetched except the *favoriteTags* list annotated by **@Lazy**. 
 The list will be loaded **entirely**	when calling *getFavoriteTags()*.
	
### Usage #

 First we create an **User** and persist it

```java
EntityManager em = entityManagerFactory.createEntityManager();

User user = new User();
user.setId(1L);
user.setFirstname("DuyHai");
user.setLastname("DOAN");
user.setAge(30);
	
// Biography
Biography bio = new Biography();
bio.setBirthPlace("VietNam");
bio.setDiplomas(Arrays.asList("Master of Science","Diplome d'ingenieur"));
bio.setDescription("Yet another framework developer");	
user.setBio(bio);

// Favorite Tags
Set<String> tags = new HashSet<String>();
tags.add("computing");
tags.add("java");
tags.add("cassandra");
user.setFavoriteTags(tags);
	
// Preferences
Map<Integer,String> preferences = new HashMap<Integer,String>();
preferences.put(1,"FR");
preferences.put(2,"French");
preferences.put(3,"Paris");
	
user.setPreferences(preferences);

// Save user
em.persist(user);
```
 Then we find it by id:

```java
User foundUser = em.find(User.class,1L);
	
// Now add some new tags
foundUser.getFavoriteTags().add("achilles"); 
	
// Save it
foundUser = em.merge(foundUser);

assertEquals("achilles",foundUser.getFavoriteTags().get(3));
```

### Wide Map

 To use **Cassandra** wide rows inside entities, add the following property to the **User** entity:

```java
@Column
private WideMap<UUID, Tweet> tweets;
```

 **Tweet** here is a simple POJO.

 The declaration for the field *tweets* is only a place holder. **WideMap** is an interface exposing some useful operations for wide row. These operations mimic Cassandra *slice range* API. Check [WideMap API][wideMapAPI] for more details.
 
 To initialize the *tweets* field, you must get an **User** entity from the EntityManager (call *find()* or *merge()*):
 
```java
User foundUser = em.find(User.class,1L);
```

 Then calling *getTweets()* on *foundUser* will return a proxy object on which you can invoke all methods:

```java
UUID uuid1 = ...
UUID uuid2 = ...
UUID uuid3 = ...
UUID uuid4 = ...
	
Tweet tweet1 = new Tweet(), tweet2 = new Tweet(), 
      tweet3 = new Tweet(), tweet4 = new Tweet();
	
// Get a WideMap proxy on "tweets" to perform slice range operations
WideMap<Integer,Tweet> myTweets = foundUser.getTweets();
	
// Insert tweets
myTweets.insert(uuid1,tweet1);
myTweets.insert(uuid2,tweet2);
myTweets.insert(uuid3,tweet3);
	
// Insert with TTL
myTweets.insert(uuid4,tweet4,150);

...
...
```
	
 Later, you can retrieved the saved tweets with *find()* methods:
 
```java
// Should return tweet2 & tweet3
List<KeyValue<UUID,Tweet>> foundRange = myTweets.find(
		uuid2,  // Start key
		uuid4,	// End key
		10,	// Limit by 10 results	
		BoundingMode.INCLUSIVE_START_BOUND_ONLY, // Include start exclude end bound
		OrderingMode.ASCENDING
);
	
assertEquals(foundRange.size(),2);	
	
// Assuming that you implemented equals() & hashCode() for Tweet class
assertEquals(foundRange.get(0).getValue(),tweet2); 
assertEquals(foundRange.get(1).getValue(),tweet3);
```
	
 The **KeyValue** type is just a holder structure to store the keys and values.		
 It is also possible to remove tweets by range using *remove()* methods:

```java
// Remove tweet2, tweet3 & tweet4
myTweets.remove(
	uuid2,	// Start key
	uuid4	// End key
);

// Return 10 first tweets in ascending order
List<KeyValue<UUID,Tweet>> remainingTweets = myTweets.find(null,null,10);	
	
// Check that tweet2, tweet3 & tweet4 have been removed indeed
assertEquals(remainingTweets.size(),2);	
assertEquals(foundRange.get(0).getValue(),tweet1); 
assertEquals(foundRange.get(1).getValue(),tweet5);
```


 And that's it. To have more details on the advanced features, please check the [Documentation].	

[Documentation]: https://github.com/doanduyhai/Achilles/wiki
[wideMapAPI]: https://github.com/doanduyhai/Achilles/wiki/WideMap-API
[DDL scripts generation]: https://github.com/doanduyhai/Achilles/wiki/DDL-Scripts-Generation