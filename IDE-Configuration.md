**Achilles** is using **[Annotation Processor]** to generate source-code at **compile time** by hooking into
the compilation lifecycle of the Java compiler.

Therefore, in order to use **Achilles**, you must configure carefully your IDE.

Right now, due to the **[buggy API]** for annotation processor in the JDK 8, it is recommended to use **[IntelliJ]**
instead of **Eclipse**

## Configuration for IntelliJ

 In **IntelliJ** IDE, first go to the **Preferences** menu
 
 ![IntelliJ Step 1](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/IntelliJ/IntelliJ_1.png)
 
 Go to **Build, Execution, Deployment** menu, expand **Compiler** and go to **Annotation Processors**
 
 ![IntelliJ Step 2](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/IntelliJ/IntelliJ_2.png)
 
 Select your project in the list on the right pane, select **Enable annotation processing**, choose 
 **Obtain processors from project classpath**, choose **Module content root** and set the following values
 for the directory:
 
 <ul>
   <li>Production sources directory: <strong>target/generated-sources/annotations</strong></li>
   <li>Test sources directory: <strong>target/generated-test-sources/test-annotations</strong></li>   
 </ul>

 ![IntelliJ Step 3](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/IntelliJ/IntelliJ_3.png)

> It's done. Now, every time you modify your entity mapping (add a new column, update an annotation, change some types ...), 
you must trigger a manual rebuild of the project so that **Achilles** can re-generate the updated meta classes.
  
## Configuration for Eclipse

 The configuration for **Eclipse** is trickier, due to the following **[buggy API]** in the JDK 8.
 
 First, right click on your project and select **Properties**
 
 ![Eclipse Step 1](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse1.png)
 
 Expand the **Java Compiler** menu, go to **Annotation Processing** and select **Enable project specific settings**,
 **Enable annotation processing** (and optionally **Enable processing in editor**).
 
 In the **Generated source directory**, put _target/generated-sources/annotations_
 
 ![Eclipse Step 2](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse2.png)
 
 **Eclipse** will add a new source folder **target/generated-sources/annotations** to your project source layout
 
 ![Eclipse Step 3](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse3.png)
 
 Unlike **IntelliJ**, **Eclipse** cannot auto detect annotation processors from the classpath and due to the
 forementioned **[buggy API]**, we need to generate the **Achilles** meta classes using **Maven**.
  
 Right-click on your project again and choose **Run As**, **Maven build...**
   
 ![Eclipse Step 4](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse4.png)
   
 In the opened popup, set **clean compile** to the **Goals:** field. Optionally you can set **clean compile -X** to have
 debug information about code generation
  
 ![Eclipse Step 5](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse5.png)
  
 To compile the code using **Achilles** annotation processor, click on the **Run** icon and choose the **Maven** build
 configuration you just created. 
  
 ![Eclipse Step 6](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse6.png)
 
> It's done. Now, every time you modify your entity mapping (add a new column, update an annotation, change some types ...), 
  you must run the **Maven** build so that **Achilles** can re-generate the updated meta classes.
 
## Buggy Annotation Processing API in JDK8
 
The main reason **Achilles** annotation processor does not work with **Eclipse** ECJ compiler is that the current
API to retrieve annotations on generic types is buggy, to say the least.
 
 I have asked a **[question]** on StackOverflow, as well as posted a **[topic]** on Oracle developer forum and a
**[thread]** on the OpenJDK mailing list but with no success so far.

 I have also asked _Brian Goetz_ and _Remy Forax_ on **[Twitter]** but no response yet, so far.
 
 If you have any idea about solving this issue, you're welcomed 
 

[Annotation Processor]: http://hannesdorfmann.com/annotation-processing/annotationprocessing101/
[IntelliJ]: https://www.jetbrains.com/idea/

[buggy API]: https://github.com/doanduyhai/Achilles/wiki/IDE-Configuration#buggy-annotation-processing-api-in-jdk8
[question]: http://stackoverflow.com/questions/31842774/how-to-get-type-annotations-attribute-values-for-variableelement-with-java8
[topic]: https://community.oracle.com/thread/3720940
[thread]: http://mail.openjdk.java.net/pipermail/core-libs-dev/2015-May/033320.html
[Twitter]: https://twitter.com/doanduyhai/status/659034514749042688