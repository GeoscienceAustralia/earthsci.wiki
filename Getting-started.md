This page provides a brief overview of the project, its structure, and how to obtain and build the source code.

## Contents ##
- [Overview](#overview)
- [Development environment](#devenv)
- [Getting the source code](#gettingsource)

<a name="overview"/>
## Overview ##

The `EarthSci RCP` project is a Java based platform built on [Eclipse e4 / RCP](http://www.eclipse.org/e4/). It's primary purpose is for the visualisation of earth science data, and it makes extensive use of the [NASA World Wind Java SDK](http://worldwind.arc.nasa.gov/java/) to provide a 3D virtual globe visualisation environment.

The project started life as a platform migration for the existing [GA World Wind Suite](https://github.com/ga-m3dv/ga-worldwind-suite) with an aim to:
- Address identified usability issues 
- Make the codebase easier to extend and maintain
- Introduce a modular plugin based architecture to make it easier to add additional functionality

The e4/RCP platform was chosen because it provides a number of desired features out-of-the-box, including:
- Comprehensive and mature UI toolkit with support for dockable views and wizards etc.
- Powerful plugin architecture that allows for developing, managing and updating plugins from remote sources
- Powerful internationalization features
- Powerful CSS-based styling features
- In-built help and 'tips' mechanisms

<a name="devenv"/>
## Development Environment ##
The following is the recommended development environment for the project.

### Required: ###
* Java 1.6+ (http://www.java.com)
* Eclipse IDE (http://www.eclipse.org/downloads/)
    * Juno+
    * Plugin Development Extensions (PDE) (http://www.eclipse.org/pde/)
* Apache Maven 3.0.4+ (http://maven.apache.org/)
* Apache Ant (http://ant.apache.org)
* Git (http://git-scm.com/)

### Recommended: ###
* Additional Eclipse IDE plugins 
    * Eclipse EGit 
    * Eclipse e4 Tools
    * E4 CSS Spy
    * m2e (Maven integration for Eclipse)
* Internet access

<a name="gettingsource"/>
## Get the source code ##
There are a number of options for obtaining the source code for `EarthSci RCP`. Each has it's own pros and cons, and the best method for developers depends on their intentions and experience using Git.

The options are described below.

### Option 1: Download the project source archive ###

This option is probably the simplest and is suitable for developers interested in playing with / using the source code with no intention of submitting patches etc.

To download the source code:

1. Navigate to https://github.com/ga-m3dv/ga-earthsci-rcp
2. Click "Downloads"
3. Select the format you would like to download the source code in (zip, tarball etc.)
4. Extract the downloaded source code to a location of your choice

### Option 2: Clone a local copy of the Git repository ###

This option is best for developers familiar with Git but who do not want to fork through github. Cloning the repository will give you access to the full history of the source code and makes it possible to submit patches at a later date.

To clone the repository locally:

1. Ensure you have Git setup appropriately (see [this page](http://help.github.com/set-up-git-redirect) if you need help setting up Git)
2. From a command line, cd to the directory you wish to clone the repository to
3. Run the following command: `>> git clone https://github.com/ga-m3dv/ga-earthsci-rcp.git`

You should now have a fully functioning local clone of the `EarthSci RCP` project. 

*Note*: This method will create a read-only repository. You will be unable to push changes back into the remote repository on Github. However, you can create manual patches using `git format-patch` or similar that can be submitted (although pull requests via Github forks are preferred - see below).

### Option 3: Fork the Git repository on github ###

This is the preferred option for developers who wish to contribute to the ongoing development of the `GA EarchSci RCP` project. This method is fully supported by Github, making it relatively simple.

To fork the repository follow the instructions [here](http://help.github.com/fork-a-repo/). The URL of the project repository is `https://github.com/ga-m3dv/ga-worldwind-rcp`