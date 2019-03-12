## Installation:
These installation instructions are suitable for windows and are tested under windows 7 and java sdk1.8.0_201. Ensure that a java development kit (preferably version 1.8.) is installed and that your the folder containing the java.exe file is in your path environment variable.

### Step 1:
Download the source code using "git clone https://github.com/DLR-VF/UrMoAC.git" on the command line in a folder of your choice.

### Step 2:
An executable jar file can be built with maven. Please install maven (https://maven.apache.org/install.html) on your computer and be sure that you include JAVA_HOME and M2_HOME in your environment variables.
Add the maven/bin folder to your path (https://en.wikipedia.org/wiki/PATH_(variable) ) variable.

### Step 3:
Open the command line. Go to the directory you just cloned. Type:
"mvn package"

et voila. All dependencies will be downloaded and there will be a new folder called target which includes the executable UrMoAccessibilityComputer-[VERSION]-SNAPSHOT-executable.jar.