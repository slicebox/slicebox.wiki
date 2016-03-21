Slicebox can be easily installed locally on any computer. This type of installation is useful if you are setting up a collaboration with a collaborator offering a public installation of slicebox; or when you wish to use slicebox for organizing and serving DICOM data. Slicebox requires Java to be installed, but no additional configuration is necessary to get started.

### Java

Slicebox runs on the Java Virtual Machine and requires a Java 8 runtime environment. If you machine does not have Java 8 installed, download and install from [java.com](https://java.com) (a JRE is sufficient). Make sure you have the `java` command located in the `bin` folder of your Java installation on the path. Check this by typing `java -version` in a command window. The response should be that you are running Java version 8.

### Installing the Universal Zip Package

* Download a zipped distribution of slicebox from [Bintray](https://bintray.com/slicebox/slicebox/installers/_latestVersion).
* Unzip in a suitable location, the Desktop or your home directory are common choices.
* The `bin` folder contains the startup scripts for running slicebox. Use `slicebox.bat` for Windows and `slicebox` for Linux/Mac. Running 
* Configure the service by editing [conf/slicebox.conf](./src/main/resources/slicebox.conf). In particular, the administrator (superuser) username and password can be configured along with the hostname and port of the service, and paths to the database and file storage. 
* The `bin` folder contains start scripts for Windows and Linux/Unix/Mac OS.
