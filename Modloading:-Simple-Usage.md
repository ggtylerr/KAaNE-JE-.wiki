As of β 0.7, custom modules in the form of .java files are now able to be launched from KAaNE directly.

To open a mod, first launch "Custom Modloader" from the menu window.

![An image showing the location of the modloader on the main window.](https://i.postimg.cc/Ss61SMFZ/Screenshot-1.png)

From there, press "OPEN" and select the ~~.java file~~ .class file you want to open.

![An image showing how to select a file, using wires.java as an example.](https://i.postimg.cc/Jn80D9v1/Screenshot-3.png)

After you selected it, the text on the right should say something like "Selected: (name)"

![An image showing an example of the above text.](https://i.postimg.cc/8PXbRH18/Screenshot-4.png)

If your mod specifies to use a different method name, press the settings icon, uncheck "Default Method Name (module)", and change the text next to it to the appropriate method name.

![An image showing how to change a method name, using the name "main" as an example.](https://i.postimg.cc/FKTcvF1M/Screenshot-5.png)

If your mod specifies to use a different class name, do the same thing but instead of unchecking "Default Method Name (module)", uncheck "Class Name = File Name".

![An image showing how to change a class name, using the name "wire" as an example.](https://i.postimg.cc/Gtt4d6Hq/Screenshot-6.png)

After you've selected a file and have the proper settings, press "LAUNCH" and the mod should launch.

![An image showing an example of a working, launched mod.](https://i.postimg.cc/d1p9MR0k/Screenshot-7.png)

If you get an error, follow the instructions it lists.

![An image showing an example of an error. In this case, the class name could not be found. The user would have to change the name in the settings or select "Class Name = File Name" again.](https://i.postimg.cc/bvM68fCw/Screenshot-8.png)