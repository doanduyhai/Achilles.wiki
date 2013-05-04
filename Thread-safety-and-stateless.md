 By design, the **Achilles**' EntityManager is stateless. It only contains references to meta data and pre-built dao. On common operations (persist, merge, remove...) it delegates the job to underlying implementation classes.

 Thus the EntityManager is thread-safe and can be

 