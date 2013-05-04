If you want to create manually all the column families instead of letting **Achilles** do it for you, you can active the log level of `ACHILLES_DDL_SCRIPT` to **DEBUG**. The creation script will be displayed:

Sample **log4j.xml** config file
```xml
	<logger name="ACHILLES_DDL_SCRIPT">
		<level value="DEBUG" />
	</logger>
```

 Expected output :
<pre> 
Create column family for entity 'integration.tests.entity.CompleteBean' : 
	create column family CompleteBean
		with key_validation_class = LongType
		and comparator = 'CompositeType(BytesType,UTF8Type,Int32Type)'
		and default_validation_class = UTF8Type
		and comment = 'Column family for entity integration.tests.entity.CompleteBean'


Create wide row column family for property 'tweets' of entity 'integration.tests.entity.CompleteBean' : 
	create column family complete_bean_tweets
		with key_validation_class = LongType
		and comparator = 'CompositeType(UUIDType)'
		and default_validation_class = UTF8Type
		and comment = 'Column family for property tweets of entity integration.tests.entity.CompleteBean'

Create wide row column family for property 'map' of entity 'integration.tests.entity.WideRowBean' : 
	create column family WideRowBean
		with key_validation_class = LongType
		and comparator = 'CompositeType(BytesType)'
		and default_validation_class = UTF8Type
		and comment = 'Column family for property map of entity integration.tests.entity.WideRowBean'
...
...
</pre>			

 As shown above:

 * One column family is created for each entity managed by **Achilles**
 * One column family is created for each **WideMap** field of an entity
 * One column family is created for each Wide Row entity