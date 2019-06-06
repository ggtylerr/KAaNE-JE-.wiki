If you want to use the latest version, you can build a file yourself using an IDE of your choice. These builds are not guaranteed to be bug-proof or complete, however.

## Table of Contents

[Downloading prerequisites](#prerequisites)

[How to build](#build)

[How to convert to EXE](#exe)

[How to launch](#launch)

<a name="prequisites"/>

## Downloading prerequisites

Download the latest commit by going to [the home page of the github,](https://github.com/GamingGuyTyler/KAaNE-JE-) pressing the green button that says "Clone or download", and press "Download ZIP"

![An image showing how to download the latest commit.](https://i.postimg.cc/QMbF4Pm9/Screenshot-1.png)

You'll also need the SwingX library, which can be downloaded [here.](https://maven.java.net/#nexus-search;gav~org.swinglabs.swingx~swingx-all~~~~kw,versionexpand) Make sure you download the jar.

NOTE: The specific version used is 1.6.4

NOTE: You do **not** need this if you're building in IntelliJ IDEA.

![An image showing how to download SwingX](https://i.postimg.cc/htQw0RSs/Screenshot-2.png)

If you don't already have Java, you'll also need to download the JDK and JRE. The version used by KAaNE [JE] is version 1.8.0.

<a name="build"/>

## How to build

The specific method differs between IDE's. Click on the IDE you're using to get specific instructions.

<!--TODO: Make Build instructions for all IDE's-->
<details>
    <summary>BlueJ</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>DrJava</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>Eclipse JDT</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>Geany</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>Greenfoot</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>IntelliJ IDEA</summary>
    <p>

1. Extract the ZIP file to a folder

2. Open the folder in IntelliJ

![An image showing the open option.](https://i.postimg.cc/q714Pd3K/Screenshot-1.png)

3. Select Build artifacts...

![An image showing the "Build Artifacts" option.](https://i.postimg.cc/JhZdX31z/Screenshot-2.png)

4. Select KAaNE.jar > Build

![An image showing the build option](https://i.postimg.cc/kX2s8NsP/Screenshot-3.png)

5. Wait for a bit for it to build

6. You're done! The output is in out/artifacts/KAaNE_jar
    </p>
</details>
<details>
    <summary>JBuilder</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>JCreator</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>JDeveloper</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>jGRASP</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>MyEclipse</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>Netbeans</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>Rational Application Builder</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>Servoy</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>SlickEdit</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>Understand</summary>
    <p>
WIP
    </p>
</details>
<details>
    <summary>XCode</summary>
    <p>
<!--Note: Probably will never be done since I don't own a Mac.-->
WIP
    </p>
</details>

<a name="convert"/>

## How to convert to EXE

If you prefer to have an EXE file instead of a JAR file, download Launch4j [here.](http://launch4j.sourceforge.net/)

If you don't know how to use Launch4j, follow these instructions:

1. Select the path where your jar file is.

2. Select a folder to place your exe file in and make a filename.

3. Label the bundled JRE path as 'jre'

It should now look like the following:

<details>
<summary>Click to show</summary>

![An image showing how the "Basic" panel in Launch4J should look like.](https://i.postimg.cc/Jzv2Grkm/Screenshot-4.png)

![An image showing how the "JRE" panel in Launch4J should look like.](https://i.postimg.cc/prLZs4Fq/Screenshot-5.png)
</details>

4. Press the gear button.

5. If you get a prompt to save a file, save it to wherever (This is your configuration file if you ever need it)

6. If it says `Successfully created (path name)`, then you've done it correctly and you now have an EXE file. 

<a name="launch"/>

## How to launch

You can launch the EXE or JAR file by itself, however it will most likely break (It depends on the config file and images)

In order to get the dependencies, follow this:

1. Move the EXE/JAR file to a different location (this will be your release folder)

2. From the project folder, copy the "imgs" folder and "config.properties" file

3. Paste them into your release folder

If your folder looks like this, you've done it correctly.

![An image showing how a release folder should look like.](https://i.postimg.cc/gkwFgTdM/Screenshot-3.png)

If you're also bundling a JRE with the EXE file, make sure to copy and paste your JRE to the release folder. You can find it at C:\Program Files\Java\jre(version#) on Windows. You'll also need to rename that folder to "jre".

![An image showing a full release folder, including a bundled JRE and EXE file.](https://i.postimg.cc/QtQ8fn39/Screenshot-6.png)