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

 The configuration for **Eclipse** requires more manual configuration because there is no support 
 for automatic annotation processor detection from classpath, contrary to **IntelliJ**.
 
 First, right click on your project and select **Properties**
 
 ![Eclipse Step 1](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse1.png)
 
 Expand the **Java Compiler** menu, go to **Annotation Processing** and select **Enable project specific settings**,
 **Enable annotation processing** (and optionally **Enable processing in editor**).
 
 In the **Generated source directory**, put _target/generated-sources/annotations_
 
 ![Eclipse Step 2](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse2.png)
 
 **Eclipse** will add a new source folder **target/generated-sources/annotations** to your project source layout.
 Then, expand the **Annotation Processing** menu and click on **Factory Path**. There you should click on the button
 **Add Variable ...**
 
 ![Eclipse Step 3](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse3.png)
 
 Select the **M2_REPO** variable and click on the button **Extend...**
 
 ![Eclipse Step 4](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse4.png)
 
 Navigate in the Maven repository folder until you find **`info/archinnov/achilles-core/<version>/achilles-core-<version>-shaded.jar`**
 and select it. 
 
> **It is important to select the shaded jar and not the normal jar**
 
 ![Eclipse Step 5](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse5.png)
 
 Back to the **Factory Path** menu, click on the **Advanced...** button 
 
 ![Eclipse Step 6](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse6.png)
 
 Ensure that you can see `info.archinnov.achilles.internals.apt.processors.AchillesProcessor` in the popup
 
 ![Eclipse Step 7](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse7.png)
 
 Validate the changes by clicking on **Apply**. If prompted to rebuild the project, select **Yes**
 
 Once the project is rebuilt, you should see new generated classes in the **target/generated-sources/annotations** folder
 
 ![Eclipse Step 8](https://raw.github.com/wiki/doanduyhai/Achilles/assets/IDE/Eclipse/Eclipse8.png)
 

[Annotation Processor]: http://hannesdorfmann.com/annotation-processing/annotationprocessing101/
[IntelliJ]: https://www.jetbrains.com/idea/
