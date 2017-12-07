# Prerequisites

Make sure you have installed [Maven](https://maven.apache.org/) in at least version `3.3`.   
If you want to contribute to proteus, setup the Eclipse IDE with the following steps:

- download the Eclipse Installer from <https://wiki.eclipse.org/Eclipse_Installer>
- download the PROtEUS setup file from <https://raw.githubusercontent.com/IoTUDresden/proteus/master/VicciProcess.setup>
- run the installer and go to advanced mode
- choose **Eclipse Modeling Tools – Mars** (newer Eclipse versions not tested)
- drop the PROtEUS setup file in the *Projects* dialog and select *Vicci Process*
- finish the installation and in Eclipse right click on some project -> *Maven* -> *Update* *Project...* and select all projects to update

# Project Structure

TODO

# Building 

A simple `mvn package` within the root directory will build the Editor, Runtime, Docker Image, Maven Repo and Eclipse Repo.   
