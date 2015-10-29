All the **[CRUD API]**, **[DSL API]** and **[Query API]** support asynchronous execution 
 
 
## Asynchronous CRUD 

### Insert

```java

	final CompletableFuture<Empty> future = userManager
		.crud()
		.insert(....)
		.executeAsync();
		
	final CompletableFuture<ExecutionInfo> future = userManager
		.crud()
		.insert(....)
		.executeAsyncWithStats();		
		
```

### Select

```java

	final CompletableFuture<User> future = userManager
		.crud()
		.findById(....)
		.getOneAsync();
		
	final CompletableFuture<Tuple2<User, ExecutionInfo>> future = userManager
		.crud()
		.findById(....)
		.getOneAsyncWithStats();		
		
```

### Delete

```java

	final CompletableFuture<Empty> future = userManager
		.crud()
		.deleteById(....)
		.executeAsync();
		
	final CompletableFuture<ExecutionInfo> future = userManager
		.crud()
		.deleteById(....)
		.executeAsyncWithStats();		

	final CompletableFuture<Empty> future = userManager
		.crud()
		.deleteByPartitionKeys(....)
		.executeAsync();
		
	final CompletableFuture<ExecutionInfo> future = userManager
		.crud()
		.deleteByPartitionKeys(....)
		.executeAsyncWithStats();		
		
```

## Asynchronous DSL

### Select

```java

	final CompletableFuture<User> future = userManager
		.dsl()
		.select()
		...
		.getOneAsync();
		
	final CompletableFuture<Tuple2<User, ExecutionInfo>> future = userManager
		.dsl()
		.select()
		...
		.getOneAsyncWithStats();		

	final CompletableFuture<List<User>> futures = userManager
		.dsl()
		.select()
		...
		.getListAsync();

	final CompletableFuture<Tuple2<List<User>, ExecutionInfo>> futures = userManager
		.dsl()
		.select()
		...
		.getListAsyncWithStats();		
				
```

### Update

```java

	final CompletableFuture<Empty> future = userManager
		.dsl()
		.update()
		...
		.executeAsync();
		
	final CompletableFuture<ExecutionInfo> future = userManager
		.dsl()
		.update()
		...
		.executeAsyncWithStats();			
		
```

### Delete

```java

	final CompletableFuture<Empty> future = userManager
		.dsl()
		.delete()
		...
		.executeAsync();
		
	final CompletableFuture<ExecutionInfo> future = userManager
		.dsl()
		.delete()
		...
		.executeAsyncWithStats();			
		
```

## Asynchronous Query

### Typed Query

```java

	final CompletableFuture<User> future = userManager
		.query()
		.typedQueryForSelect(...)
		...
		.getOneAsync();

	final CompletableFuture<Tuple2<User, ExecutionInfo>> future = userManager
		.query()
		.typedQueryForSelect(...)
		...
		.getOneAsyncWithStats();
				
	final CompletableFuture<List<User>> futures = userManager
		.query()
		.typedQueryForSelect(...)
		...
		.getListAsync();

	final CompletableFuture<Tuple2<List<User>, ExecutionInfo>> futures = userManager
		.query()
		.typedQueryForSelect(...)
		...
		.getListAsyncWithStats();				
```		

### Native Query

```java

	final CompletableFuture<TypedMap> future = userManager
		.query()
		.nativeQuery(...)
		...
		.getOneAsync();

	final CompletableFuture<Tuple2<TypedMap, ExecutionInfo>> future = userManager
		.query()
		.nativeQuery(...)
		...
		.getOneAsyncWithStats();

	final CompletableFuture<List<TypedMap>> futures = userManager
		.query()
		.nativeQuery(...)
		...
		.getListAsync();

	final CompletableFuture<Tuple2<List<TypedMap>, ExecutionInfo>> futures = userManager
		.query()
		.nativeQuery(...)
		...
		.getListAsyncWithStats();
		
	final CompletableFuture<Empty> future = userManager
		.query()
		.nativeQuery(...)
		...
		.executeAsync();

	final CompletableFuture<ExecutionInfo> future = userManager
		.query()
		.nativeQuery(...)
		...
		.executeAsyncWithStats();	
			
```		

## The Empty enum

It is just a marker enum. Sometimes an operation does not return any meaningful result (like `delete()` or `update()`). 
Still we need to be able to ensure that the asynchronous operation has been executed correctly by calling `get()`. 
If the execution has been successful, the singleton Empty is returned, otherwise an exception is raised

## Exception Handling

All exceptions that could be raised during the blocking call to `get()` will return the following runtime exception

* DriverException
* DriverInternalError
* AchillesLightWeightTransactionException
* AchillesBeanValidationException
* AchillesInvalidTableException
* AchillesStaleObjectStateException
* AchillesException


## Thread Pooling

By default a Thread Pool executor with a **LinkedBlockingQueue** of size 1000 will be used for all asynchronous operations.
The default configuration of this thread pool is given below

```java 

    new ThreadPoolExecutor(5, 20, 60, TimeUnit.SECONDS, 
    new LinkedBlockingQueue<Runnable>(1000), 
    new DefaultExecutorThreadFactory());

```

The default implementation of the **`ThreadFactory`** is

```java

    public class DefaultExecutorThreadFactory implements ThreadFactory {

        private static final Logger logger = getLogger("achilles-default-executor");
    
        private final AtomicInteger threadNumber = new AtomicInteger(0);
        private Thread.UncaughtExceptionHandler uncaughtExceptionHandler = new Thread.UncaughtExceptionHandler() {
            @Override
            public void uncaughtException(Thread t, Throwable e) {
                logger.error("Uncaught asynchronous exception : "+e.getMessage(), e);
            }
        };
    
        @Override
        public Thread newThread(Runnable r) {
            Thread thread = new Thread(r);
            thread.setName("achilles-default-executor-" + threadNumber.incrementAndGet());
            thread.setDaemon(true);
            thread.setUncaughtExceptionHandler(uncaughtExceptionHandler);
            return thread;
        }
    }
```

 Of course, you call provide your own thread pool or configure the default thread pool with your custom parameters. 
Please refer to **[Thread Pool Config]** 

 To close properly the thread pool on application removal, **Achilles** exposes the `ManagerFactory.shutDown()` method. 
This method is annotated with `javax.annotation.PreDestroy` so that in a managed contained, it will be invoked automatically.
Otherwise you can always manually call the `shutDown()`method.

[CRUD API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#crud
[DSL API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#dsl
[Query API]: https://github.com/doanduyhai/Achilles/wiki/Manager-API#query
[Thread Pool Config]: https://github.com/doanduyhai/Achilles/wiki/Configuration-Parameters#asynchronous-operations
