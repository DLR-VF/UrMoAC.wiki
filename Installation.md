These installation instructions are suitable for windows and are tested under windows 10 and [Java](https://java.com/) sdk1.8.0_201. Ensure that a Java Development Kit (preferably version 1.8) is installed and that the folder containing the java.exe file is in your path environment variable.

## Download the latest release
The easiest way is to download the latest release. It should contain everything needed to run the software.

As UrMoAC is a Java application, the most simple way to obtain a valid version is to download the latest release from [https://github.com/DLR-VF/UrMoAC/releases](https://github.com/DLR-VF/UrMoAC/releases).

Please note that this online documentation describes the current version under development (see [this blog entry for an explanation](http://krajzewicz.de/blog/workflow-for-documenting-open-source-software.php)). Each release should have an own documentation located in the **docs** subfolder.

## Install using Maven
### Step 1:
Be sure that you have installed git and download the source code using 

    git clone https://github.com/DLR-VF/UrMoAC.git

on the command line in a folder of your choice.

### Step 2:
An executable jar file can be built with maven. Please install maven (https://maven.apache.org/install.html) on your computer and be sure that you include JAVA_HOME and M2_HOME in your environment variables.
Add the maven/bin folder to your path (https://en.wikipedia.org/wiki/PATH_(variable) ) variable.

### Step 3:
Open the command line. Go to the directory you just cloned. Type:

    mvn package

et voila. All dependencies will be downloaded and there will be a new folder called target which includes the executable UrMoAccessibilityComputer-[VERSION]-SNAPSHOT-executable.jar.


## Eclipse import

Install m2e plugin for eclipse.
Be sure that you have installed git and
download the source code using "git clone https://github.com/DLR-VF/UrMoAC.git" on the command line in a folder of your choice.

Open Eclipse and use File->import. Click on Maven-> existing Maven Projects -> next

The root directory on the next page should be your cloned folder. Select the pom.xml under projects and click on finish.

Now you should have an eclipse Maven project where you can run and debug the java code.
