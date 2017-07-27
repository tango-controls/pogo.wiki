Welcome to the pogo wiki!

# How to develop Pogo using IntelliJ IDEA

> valid only for Mavenization2 branch

## Importing Pogo project to IntelliJ IDEA

FUnnamedirst clone this repo: `git clone git@github.com:tango-controls/pogo.git` && `cd pogo`

Checkout Mavenization2 branch: `git checkout Mavenization2`

Launch IDEA and import a new project:

![import](images/import.png)

In the next window choose __pom.xml__ under __fr.esrf.tango.pogo.parent__ folder in the cloned directory:

![import1](images/import1.png)

In the next window set project root to the pogo directory and check _Search for projects recursively_

![import2](images/import2.png) 

In the next window uncheck fr.esrf.tango.pogo.ui project to import:

![import3](images/import3.png)

In the following windows choose JDK and set project's name. Once finished standard IDEA window appears:

![import4](images/import4.png)

## Build Pogo with maven

To build Pogo go to _fr.esrf.tango.pogo.parent_ folder and execute `mvn install`:

![import6](images/import6.png)

Maven builds and installs each module independently into the local repository (usually `$HOME/.m2/repository`). Resulting .jar files can be found in the corresponding module target folder e.g. _fr.esrf.tango.pogo/target_.

.jar file Pogo-X.X.X.jar in org.tango.pogo_gui/target folder is executable.

Once Pogo has been built re-import maven project:

![import7](images/import7.png)

This will force IDEA to add generated source folders (src-gen and xtend-gen) to the classpath.

## Launch Pogo from IntelliJ IDEA

To launch Pogo from IDEA: first -- import the project; second -- configure launcher:

_Run_ -> _Edit configurations..._

![import5](images/import5.png)

