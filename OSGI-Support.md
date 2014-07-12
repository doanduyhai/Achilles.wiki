
 **Achilles** is pulling the **`org.reflections`** and **`CGLib`** libraries for entities parsing and proxy creation. Both libraries
deal with **`ClassLoader`** for their job.
  

 In an **OSGI** container, there are several classloader. The class loader used for running the code may not be the same as the one used for loading the classes.
  

 To make **Achilles** work in an **OSGI** environment, you can pass a custom class loader to the parameter **OSGI_CLASS_LOADER** to make **Achilles** use it instead of the default class loader 
