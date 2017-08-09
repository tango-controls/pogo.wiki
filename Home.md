Welcome to the pogo wiki!

# How to develop Pogo using IntelliJ IDEA and Maven

> valid only for Mavenization2 branch

## Importing Pogo project to IntelliJ IDEA

First clone this repo: `git clone git@github.com:tango-controls/pogo.git` && `cd pogo`

Checkout Mavenization2 branch: `git checkout Mavenization2`

Launch IDEA and open a new project:

_File_ -> _Open..._

![import1](images/import1.png)

IDEA will take its time to resolve all dependencies and may ask to import a maven project. In the end you should see a project with 4 modules:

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

## Release Pogo using maven

> Disclaimer: due to known issue that Maven does not support _flat_ project structure, required by eclipse and xtex plugin. This procedure can not be fully automatized :(

1. tag repo
2. clone fresh
3. update-versions in release
4. deploy Pogo
5. update-versions in local




