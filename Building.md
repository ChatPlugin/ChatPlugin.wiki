It is possible to build ChatPlugin from its source to run the latest version available, which contains the last known bugs' fixes and new features.
The plugin uses [Gradle](https://gradle.org/) to speed up the process of building.

# Setup
## Java
Even though the process will most likely work with newer Java versions, [Java 8](https://www.java.com/en/download/manual.jsp) is the only supported version for now. If you have multiple Java versions installed on your system, make sure you are running it by checking the following command's output:

```bat
java -version
```

...which, on Windows, should produce the following:

![java -version example](https://i.imgur.com/utCyek9.png)

Just check for the "1.8.0" string, the build number (`202`, in my case) is irrelevant.

### `JAVA_HOME`
You might configure the `JAVA_HOME` environment variable to point to your Java 8 installation to avoid inconveniences with some IDEs like Eclipse.

## Git
[Git](https://git-scm.com/downloads) is used to automate the repository's download process. Execute the following command inside of a directory to download the plugin's source.

```bat
git clone https://github.com/ChatPlugin/ChatPlugin.git
```

It is also possible to download the code using the "Download ZIP" option of the green "<> Code" button in the [repository's main page](/ChatPlugin/ChatPlugin):

![Code button example](https://i.imgur.com/vdA6pX4.png)

Extract the zipped folder's contents to a new directory if you use this method.

# Building artifacts
To build artifacts, simply run the following command inside of the main folder:

```bat
gradlew build
```

You will find the runnable JAR at `ChatPlugin/free/build/libs/ChatPlugin-FREE-1.X.x.jar`.

# Editing source
Once you have cloned the repository, it is possible to import the project into an IDE to perform some changes before building it. The following guide shows how to do that using the [Eclipse](https://www.eclipse.org/downloads/) IDE.

1. Press "Help -> Eclipse Marketplace..." (Alt + H, M) to open the Eclipse Marketplace, then search for "Gradle" and download the "Buildship Gradle Integration X.x" if it not already installed:

![Eclipse Marketplace](https://i.imgur.com/stiCVti.png)

2. Restart the IDE if you are asked to do it

3. Press "File -> Import..." (Alt + F, I) to open the import wizard, select "Existing Gradle Project" under "Gradle" and click "Next" (Alt + N):

![Import wizard](https://i.imgur.com/Y9QETlJ.png)

4. Browse to the folder you have just downloaded and click "Finish" (Alt + F)

5. Apply your modifications

6. Build the project using one of the following tasks from the "Gradle Tasks" view ([how to open it?](https://stackoverflow.com/questions/47738157/how-can-i-add-the-eclipse-gradle-task-tab)):

![Gradle Tasks view](https://i.imgur.com/0yq9auq.png)

7. Open the "Console" view to check the program's output

8. You can find your JAR at `ChatPlugin/free/build/libs/ChatPlugin-FREE-1.X.x.jar`