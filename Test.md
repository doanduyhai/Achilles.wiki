```java
 MyEntity entity = em.getReference(MyEntity.class,"a key");
 KeyValueIterator<String,String> iterator = entity.getWideMap().iterator(null,"\uFFFFF",100);
 while(iterator.hasNext())
 {
   //do something
 }
```

```java
@Override
public void addTweetToDay(String login, String day)
{
	HColumn<String, Long> result = HFactory.createColumnQuery(keyspaceOperator, se, se, le)
	.setColumnFamily(DAYLINE_CF)
		.setKey(day).setName(login).execute().get();

	long count = 0;

	if (result != null && result.getValue() != null)
	{
		count = result.getValue();
	}
	Mutator<String> mutator = HFactory.createMutator(keyspaceOperator, se);
	mutator.insert(day, DAYLINE_CF, HFactory.createColumn(login, count + 1, se, le));
}
```

```java
@Override
public void addTweetToDay(String login, String day)
{
	TweetCountEntity entity = em.getReference(TweetCountEntity.class,day);
	WideMap<String,Counter> tweetCountsPerUser = entity.getTweetCounts();
	Counter counterForUser = tweetCountsPerUser.findValue(login);
	if(counterForUser.get() != null)
	{
		counterForUser.incr();
	}
}
```