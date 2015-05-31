Since version **3.0.8**, Achilles exposes an asynchronous API that mirrors the existing API.

 The asynchronous API mirrors the existing API and instead of returning a entity or a list of entity, it will return
a **[ListenableFuture]** (from **Guava**) wrapping the result.  

 To access the asynchronous API, you must create an **`AsyncManager`** from the **`PersistenceManagerFactory`**
 
```java
 
 AsyncManager asyncManager = persistenceManagerFactory.createAsyncManager();
 
``` 

 From this thread-safe instance of **`AsyncManager`** you can call the asynchronous API
 
## AsyncManager API

<br/>
 
<table border="1">
	<thead>
		<tr>
			<th>Method</th>
			<th>Return type</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>insert(T entity) and all its variants</td>
			<td>AchillesFuture&lt;T&gt;</td>
		</tr>
		<tr>
			<td>update(T entity) and all its variants</td>
			<td>AchillesFuture&lt;T&gt;</td>
		</tr>		
		<tr>
			<td>insertOrUpdate(T entity) and all its variants</td>
			<td>AchillesFuture&lt;T&gt;</td>
		</tr>
		<tr>
			<td>delete(T entity) and all its variants</td>
			<td>AchillesFuture&lt;T&gt;</td>
		</tr>								
		<tr>
			<td>deleteById(T entity) and all its variants</td>
			<td>AchillesFuture&lt;Empty&gt;</td>
		</tr>
		<tr>
			<td>find(Class&lt;T&gt; entityClass, Object primaryKey) and all its variants</td>
			<td>AchillesFuture&lt;T&gt;</td>
		</tr>
		<tr>
			<td>sliceQuery(Class&lt;T&gt; entityClass)</td>
			<td>SliceQueryBuilderAsync&lt;T&gt;</td>
		</tr>				
		<tr>
			<td>indexedQuery(Class&lt;T&gt; entityClass, IndexCondition indexCondition)</td>
			<td>AsyncTypedQuery&lt;T&gt;</td>
		</tr>	
		<tr>
			<td>typedQuery(Class&lt;T&gt; entityClass, Statement statement)</td>
			<td>AsyncTypedQuery&lt;T&gt;</td>
		</tr>			
		<tr>
			<td>nativeQuery(Statement statement) and all its variants</td>
			<td>AsyncNativeQuery</td>
		</tr>
		<tr>
			<td>createLoggedBatch()</td>
			<td>AsyncBatch</td>
		</tr>	
		<tr>
			<td>createUnloggedBatch()</td>
			<td>AsyncBatch</td>
		</tr>	
		<tr>
			<td>createOrderedLoggedBatch()</td>
			<td>AsyncBatch</td>
		</tr>													
		<tr>
			<td>createOrderedUnloggedBatch()</td>
			<td>AsyncBatch</td>
		</tr>													
	</tbody>
</table>


## AsyncSliceQueryBuilder API

It will return the same DSL as for synchronous operation excepts that
 
_SELECT_ methods will return:
 
* AchillesFuture&lt;T&gt;
* AchillesFuture&lt;List&lt;T&gt;&gt;

_ITERATOR_ methods will return:
 
* AchillesFuture&lt;Iterator&lt;T&gt;&gt;

_DELETE_ methods will return:
 
* AchillesFuture&lt;Empty&gt;


## AsyncTypedQuery&lt;T&gt; API

<br/>
 
<table border="1">
	<thead>
		<tr>
			<th>Method</th>
			<th>Return type</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>get(FutureCallback&lt;Object&gt;... asyncListeners)</td>
			<td>AchillesFuture&lt;List&lt;T&gt;&gt;</td>
		</tr>
		<tr>
			<td>getFirst(FutureCallback&lt;Object&gt;... asyncListeners)</td>
			<td>AchillesFuture&lt;T&gt;</td>
		</tr>		
    </tbody>
</table>    

## AsyncNativeQuery API

<br/>
 
<table border="1">
	<thead>
		<tr>
			<th>Method</th>
			<th>Return type</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>get(FutureCallback&lt;Object&gt;... asyncListeners)</td>
			<td>AchillesFuture&lt;List&lt;T&gt;&lt;</td>
		</tr>
		<tr>
			<td>getFirst(FutureCallback&lt;Object&gt;... asyncListeners)</td>
			<td>AchillesFuture&lt;T&gt;</td>
		</tr>	
		<tr>
			<td>execute(FutureCallback&lt;Object&gt;... asyncListeners)</td>
			<td>AchillesFuture&lt;Empty&gt;</td>
		</tr>	
		<tr>
			<td>iterator(FutureCallback&lt;Object&gt;... asyncListeners)</td>
			<td>AchillesFuture&lt;Iterator&lt;TypedMap&gt;&gt;</td>
		</tr>						
    </tbody>
</table>    

## AsyncBatch API

<br/>
 
<table border="1">
	<thead>
		<tr>
			<th>Method</th>
			<th>Return type</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>asyncEndBatch(FutureCallback&lt;Object&gt;... asyncListeners)</td>
			<td>AchillesFuture&lt;Empty&gt;</td>
		</tr>
		<tr>
			<td>asyncEndBatch()</td>
			<td>AchillesFuture&lt;Empty&gt;</td>
		</tr>		
    </tbody>
</table>    

## Custom Future Classes

There are several classes that have been introduced for asynchronous operations support:

* **AchillesFuture&lt;T&gt;**: extends the **[ListenableFuture]** class with one method **`getImmediately()`**. This method intercepts
all exceptions that could be raised during the blocking call to `get()` and return the following runtime exception

    * DriverException
    * DriverInternalError
    * AchillesLightWeightTransactionException
    * AchillesBeanValidationException
    * AchillesInvalidTableException
    * AchillesStaleObjectStateException
    * AchillesException

* **Empty**: it is just a marker enum. Sometimes an operation does not return any meaningful result (like `delete()` or `endBatch()`). 
Still we need to be able to ensure that the asynchronous operation has been executed correctly by calling `get()`. 
If the execution has been successful, the singleton Empty is returned, otherwise an exception is raised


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

 To close properly the thread pool on application removal, **Achilles** exposes the `PersistenceManagerFactory.shutDown()` method. 
This method is annotated with `javax.annotation.PreDestroy` so that in a managed contained, it will be invoked automatically.
Otherwise you can always manually call the `shutDown()`method.


[ListenableFuture]: http://docs.guava-libraries.googlecode.com/git/javadoc/com/google/common/util/concurrent/ListenableFuture.html
[Thread Pool Config]: https://github.com/doanduyhai/Achilles/wiki/Configuration-Parameters#asynchronous-operations
