This page provides a brief overview of the project, its structure, and how to obtain and build the source code.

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