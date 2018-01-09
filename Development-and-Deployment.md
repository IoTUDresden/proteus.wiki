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

+ bundles

   This folder contains all java source code.
   
+ products

   This folder contains all configurations for the products which should be build (editor, vicci-runtime).

+ sites

   This folder contains all configurations for the sites which should be build. 
   At the moment it contains only the p2 site.
   The Maven site is build with the command `mvn deploy` from the root project folder. 
   After the build, there is a folder `$PROJECT_ROOT/target/repo` (defined in the root pom under the var `built.repo.dir`) with the Maven repo.

+ TargetPlatform

   This actually should move to [proteus-deps](https://github.com/IoTUDresden/proteus-deps) repo. 
   It contains all p2 dependencies which are not available from existing p2 repos. The used libraries are pulled from Maven Central and are transformed to OSGi plugins. The TargetPlatform is not part of the default build process. 
   To create the third party dependency repository, go to the TargetPlatform folder and execute `mvn p2:site`.
   After pushing the p2 repo to Github Pages, you can add all these libraries to the TargetPlatform of the Process Editor.

   Use the following update site: [https://iotudresden.github.io/proteus-deps/](https://iotudresden.github.io/proteus-deps/)

# Building 

A simple `mvn package` within the root directory will build the Editor, Runtime, Docker Image, Maven Repo and Eclipse Repo.   

# Travis CI

[![Build Status](https://travis-ci.org/IoTUDresden/proteus.svg?branch=master)](https://travis-ci.org/IoTUDresden/proteus)

We are using [Travis CI](https://travis-ci.org/IoTUDresden/proteus) for building and deploying most of the PROtEUS parts.   
Note: Deployment is only triggered if something is pushed to the `master` branch AND a tag is given. On every other branch, deployment is ignored but the build by Travis is triggered.

If you push something to the Github Repo and dont want Travis to get triggered, just include `[ci skip]` in your commit message. For example you want to edit the Readme.MD without build and deploy a new version.

Note: Besides the `travis.yml` there is also a `deploy.sh` which is executed by Travis CI. This deploy script should run before any other deployment, because it will prepare the releases folder which is published with the help of the Travis CI releases provider.

## Github Releases

On branch `master` the editor for x64 platforms (MacOSX, Win, Linux) and the Vicci-Runtime are deployed under [Github Releases](https://github.com/IoTUDresden/proteus/releases).

## proteus-repo

Available under [https://iotudresden.github.io/proteus-repo/](https://iotudresden.github.io/proteus-repo/).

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
