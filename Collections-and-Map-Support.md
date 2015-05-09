**Achilles** support mapping for Set, List and Map types. The underlying implementation returned by a *managed*
 entity is a HashSet, ArrayList and HashMap.
 
 Example:
```java

	@Entity
	public class PlayerStats 
	{
		@PartitionKey
		private Long id;
	
		@Column
		private Set<Rank> earnedRanks;
			
		@Column
		private List<String> favoriteItems;
	
		@Column
		private Map<Long,Integer> levelsScore;		
	} 
```
>	Collection or map values are loaded entirely in memory. Therefore we strongly advise to limit the use of collections and maps for **small number of items (<1000)**.
 

 
 
