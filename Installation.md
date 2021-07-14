## Prerequisites
These instructions are written for and tested with Java 8 (1.8.0) as the minimum version. Ensure that a Java Development Kit of the recommended version or higher is installed and that the folder containing the **java.exe** is in your **PATH** environment variable.

Furthermore, a **PostgreSQL** database is required to work with UrMoAC. The latest available release for your platform is available here: [https://www.postgresql.org/download/](https://www.postgresql.org/download/).

Additionally, the extension **PostGIS** is needed, to enable the database to handle geographical data. All downloads and instructions are available here: [https://postgis.net/install/](https://postgis.net/install/)

For purposes of version control, the usage of **[Git](https://git-scm.com/downloads)** is recommended.
## Download the latest release without an IDE
The easiest way is to download the latest release. It should contain everything needed to run the software.

As UrMoAC is a Java application, the most simple way to obtain a valid version is to download the latest release from [https://github.com/DLR-VF/UrMoAC/releases](https://github.com/DLR-VF/UrMoAC/releases).

Please note that this online documentation describes the current version under development (see [this blog entry for an explanation](http://krajzewicz.de/blog/workflow-for-documenting-open-source-software.php)). Each release should have an own documentation located in the **docs** subfolder.

## Build using Maven
### Step 1:
Be sure that you have installed **Git** to download the source code using 

    git clone https://github.com/DLR-VF/UrMoAC.git

on the command line in a folder of your choice.

### Step 2:
An executable jar file can be built with Maven. Please install Maven (https://maven.apache.org/install.html) on your computer, and be sure that you include JAVA_HOME and M2_HOME in your environment variables.
Add the maven/bin folder to your [path](https:/en.wikipedia.org/wiki/PATH_(variable)) variable.

### Step 3:
Open the command line. Go to the directory you just cloned. Type:

    mvn package

et voilà. All dependencies will be downloaded and there will be a new folder called target which includes the executable UrMoAccessibilityComputer-[VERSION]-SNAPSHOT-executable.jar.


## Eclipse import

Install m2e plugin for eclipse.
Be sure that you have installed git and
download the source code using

    git clone https://github.com/DLR-VF/UrMoAC.git

on the command line in a folder of your choice.

Open Eclipse and use File->import. Click on Maven-> existing Maven Projects -> next

The root directory on the next page should be your cloned folder. Select the pom.xml under projects and click on finish.

Now you should have an eclipse Maven project where you can run and debug the java code.

## IntelliJ import

### Start a new project with VCS
Start a new project with the latest version of UrMoAC via the "get from VCS" option in IntelliJ. Select **Git** as version control and paste the following URL if you are using SSH: 


    git@github.com:DLR-VF/UrMoAC.git


Then continue with next. 

You may have to enter your SSH-key passphrase now. Alternatively, you can clone the project via HTTPS: [https://github.com/DLR-VF/UrMoAC.git](https://github.com/DLR-VF/UrMoAC.git).

After that, the most recent version is downloaded and opened as a new project in IntelliJ. 

### Build using Maven

In the new project, select File --> Project Structure. Under the section "Project settings" select your Project SDK. The recommended version is Java 8 (sometimes also referred to by the version name 1.8.0).

To build the project using Maven, select View --> Tool Windows --> Maven. A new tool window should appear on the right side of your IDE. In the dropdown menu, select your project name --> Lifecycle. There, select `package` by double-clicking to build the project. This yields the same results as in Step 3 of ["Build using Maven"](https://github.com/DLR-VF/UrMoAC/wiki/Installation#install-using-maven).