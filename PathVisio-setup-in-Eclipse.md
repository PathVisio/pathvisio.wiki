Note: Images will be added later, however the steps below are complete.

# Building with Ant:

1. Download Eclipse, one of the Java developers versions (Tested with Neon 3, Eclipse IDE for Committers, 32 bit, on Windows ([download](https://www.eclipse.org/downloads/packages/eclipse-ide-eclipse-committers/neon3))). ([other versions](https://www.eclipse.org/downloads/packages/release/neon/3))

    1. In Eclipse, change one of the settings for the build.xml file (in the org.pathvisio.core), to allow for special characters. This is located in the toolbar under File/Properties. Then, under Resource/Attribute/Text file encoding, select other, and then UTF-8.

![image alt text](image_0.png)

2. Either work with the command line, or download Github Desktop ([download](https://desktop.github.com/)).

3. Fork the Pathvisio github repository to your own account, click on "Clone or Download" (green button), and then on “Open in Desktop”.

4. In the toolbar, click on FILE/Import/General/"Existing Project into workspace” and click next.

![image alt text](image_1.png)

5. Browse to the folder where your local installation of the repository is saved and select it. All folders and files will be shown in the main field of this page. Deselect the Launcher (in Modules folder).

6. Click on finish.

7. The different folders from the github repository should now appear on the left in your workspace (under package explorer). Normally, errors will show up at this point.

8. In order to set the correct dependencies, you should select a target platform, with the correct library. From the toolbar, select Window/Preferences. In the pop-up menu, click on Plugin Development/Target Platform. Click on Add.

![image alt text](image_2.png)

9. Select the first option (Nothing, start with an empty target definition), and click next; Choose a name for your target platform, click add, select directory, click next: 

![image alt text](image_3.png)

10. Select the folder called "lib" from the pathvisio repository (which you installed locally on your computer). Click Finish (2x), after which you should see the following change in the Preferences panel:

![image alt text](image_4.png)

11. Select the new target platform you created (in the example called Pathvisio), click Apply and then OK. Now Eclipse will build the workspace.

12. The Package Explorer should now show only one red cross for a folder:

![image alt text](image_5.png)

13. Select the build.xml file (under org.pathvisio.core), and with right click select Run as/ 1. Ant build.

![image alt text](image_6.png) 

14. You should see the output in the Console window (Text: BUILD SUCCESSFUL
Total time: 6 seconds)***

15. Click on the main folder (org.pathvisio.core) and press F5 to refresh the folder. Now, all the red crosses on the folder should have disappeared.

16. In order to see the changes that you made to the code in Pathvisio, you have to create an option to run Pathvisio from your Eclipse code in Eclipse. Click on arrow next to the green run button (See image below), and select Run Configuration...

![image alt text](image_7.png)

17. Select OSGi framework, double click.

![image alt text](image_8.png)

18. Create a name for your run configuration (in the example PathVisioRun), click Apply and then Run.

19. You should now be good to go. Start coding and have fun ;)

*** If the build fails due to the Java version used (NOTE:  PV needs the Java Developer Kit (JDK), not the Java Runtime Environment (JRE)), please take the following steps:

![image alt text](image_9.png)

1. Go to Window → Preferences, and search for Java. One option is called "Installed JREs":

![image alt text](image_10.png)

2. Click on "Add…" , then “standard VM” and select the local folder where you have a locally installed JDK version of java. Rebuild the workspace (by clicking Apply in the preference menu again.) and try to rebuild Pathvisio with Ant (step 12).

3. If the above doesn’t work, add the JDK-HOME to your classpath. For more information on why to use JDK iso JRE, see: https://stackoverflow.com/questions/1906445/what-is-the-difference-between-jdk-and-jre )