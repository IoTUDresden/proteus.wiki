# Prerequisites

Make sure you have installed [Maven](https://maven.apache.org/) in at least version `3.3`.   
If you want to contribute to PROtEUS, setup the Eclipse IDE with the following steps:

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

# Travis CI

[![Build Status](https://travis-ci.org/IoTUDresden/proteus.svg?branch=master)](https://travis-ci.org/IoTUDresden/proteus)

We are using [Travis CI](https://travis-ci.org/IoTUDresden/proteus) for building and deploying most of the PROtEUS parts.   
Note: Deployment is only triggered if something is pushed to the master branch. On every other branch, deployment is ignored but the build by Travis is triggered.

If you push something to the Github Repo and dont want Travis to get triggered, just include `[ci skip]` in your commit message. For example you want to edit the Readme.MD without build and deploy a new version.

## Github Releases

On branch `master` the editor for x64 platforms (MacOSX, Win, Linux) and the Vicci-Runtime are deployed under [Github Releases](https://github.com/IoTUDresden/proteus/releases)

## proteus-repo

On branch `master` the p2 (Eclipse) and Maven repositories are deployed to the [proteus-repo](https://github.com/IoTUDresden/proteus-repo/tree/gh-pages).   
Other applications like the [Feedback-Service](https://github.com/IoTUDresden/feedback-service) or [SmartCps](https://github.com/IoTUDresden/smartcps) are using some of the PROtEUS API (like Process Model and Client) and can pull the corresponding libraries via Maven or Gradle.
The p2 repo contains only the editor plugins. So existing process editor instances are able to update to new versions in the future.

***Gradle Example:***
``` 
repositories {
  maven { url 'https://IoTUDresden.github.io/proteus-repo/maven/snapshot' }
}

dependencies {

  compile 'eu.vicci.proteus.bundles.model:eu.vicci.process.model:1.0.0-SNAPSHOT',
	      'eu.vicci.proteus.bundles.model:eu.vicci.process.core:1.0.0-SNAPSHOT',
	      'eu.vicci.proteus.bundles.model:eu.vicci.process.model.util:1.0.0-SNAPSHOT'
}
``` 
