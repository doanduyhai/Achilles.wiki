### Removing proxy

 Sometimes you may want to pass the a **proxified** entity to a client over the wire. In this case 
 you need to rely on some serializer like **Jackson** or **JAXB** to name the few.
 
 The issue is that the **proxified** entity is indeed a proxy object you don't want to pass to the serializer.
 The good old solution for this is creating DTO objects and some mappers to copy data back and forth.
 
 To save you this hassle, **Achilles** provides some useful methods to remove proxy from a *managed* 
 entity or a collection/list/set of **proxified** entities:

```java
    
    public <T> T removeProxy(T proxy)
        
    public <T> Collection<T> removeProxy(Collection<T> proxies)
        
    public <T> List<T> removeProxy(List<T> proxies)
        
    public <T> Set<T> removeProxy(Set<T> proxies)
```

 This way you can pass the **real** object to your favorite serializer and avoid the DTO/VO pattern.

Example:

```java

    @RequestMapping(value = "/timeline", method = RequestMethod.GET, produces = "application/json")
    @ResponseBody
    public List<Tweet> getTimeline(@RequestParam String userLogin, @RequestParam int length)
    {
    	return manager.removeProxy(userService.getTimeline(userLogin, length));
    }  
    
```

 In the above code, since the returned list of **Tweet** entities will be JSON serialized and returned to 
 the client, it's better to return the real object rather that the proxy one. 
  
### Forced initialization

 **Achilles** provides a method to force initialization
 of all **Counter** fields on your entity:  `PersistenceManager.initialize()`.

```java

    public <T> void initialize(T entity)
    	
    public <T> void initialize(Collection<T> entities)
    	
    public <T> void initialize(List<T> entities)
    	
    public <T> void initialize(Set<T> entities)
```
 This way, your counter field will be populated with real value from **Cassandra** before being serialized
