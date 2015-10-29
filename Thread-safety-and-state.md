 By design, **Achilles**  `ManagerFactory` and `Manager` are stateless. 
They only contain references to meta data and pre-built prepared statements. 
For common operations the `Manager` delegates the job to underlying implementation classes.

 Thus they are  **thread-safe** and can be injected as a singleton in any of your DAO/Services.

Example:

```java
	...
	@Inject
	private User_Manager userManager;
	...
	...
```
