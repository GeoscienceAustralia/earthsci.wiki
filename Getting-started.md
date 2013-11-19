This page provides a brief overview of the project, its structure, and how to obtain and build the source code.

## Contents ##
- [Overview](#overview)
- [Project structure](#structure)
	- [Plugins and features](#pluginsFeatures)
- [Development environment](#devenv)
- [Getting the source code](#gettingsource)
- [Setting up in Eclipse](#setupeclipse)
- [Running from Eclipse](#runeclipse)
- [Building from Maven](#buildmaven)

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

For developers unfamiliar with Eclipse development, take a look at the excellent tutorials maintained by Lars Vogel at [Vogella.com](http://www.vogella.com/eclipse.html).

<a name="structure"/>
## Project structure ##
The overall project structure is as follows:

    -- pom.xml				The master POM file. Will build all plugins, features and products.
    |- parent-pom.xml		A common parent POM that should be referenced by all plugin POMs.
    |- externals\			Contains all included third-party plugins (e.g. NASA World Wind)
    |- plugins\				Contains all plugin projects developed as part of the platform. This includes test plugins.
    |- features\			Contains all feature projects developed as part of the platform. This includes product features.
    |- webstart\			Contains a utility project used to generate webstart JNLP definitions for
    |- verifier\			Contains a utility project that checks the configuration of plugins and features and fails the build if it detects mis-configured projects etc. 

<a name="pluginsFeatures"/>
### Plugins and Features ###

The project follows the Eclipse application pattern, and is composed of a number of plugins (or bundles) and features (groups of plugins that are related).

<table>
	<thead><tr><td><b>Plugin</b></td><td><b>Description</b></td></tr></thead>
	<tbody>
		<tr><td>au.gov.ga.earthsci.core</td><td>The core, non-UI components of the EarthSci platform</td></tr>
		<tr><td>au.gov.ga.earthsci.core.tests</td><td>Tests for the core plugin</td></tr>
		
		<tr><td>au.gov.ga.earthsci.application</td><td>The core UI components of the EarthSci platform</td></tr>
		<tr><td>au.gov.ga.earthsci.application.tests</td><td>Tests for the application UI plugin</td></tr>
		
		<tr><td>au.gov.ga.earthsci.common</td><td>Shared, reusable non-UI components</td></tr>
		<tr><td>au.gov.ga.earthsci.common.tests</td><td>Tests for the common components</td></tr>
		<tr><td>au.gov.ga.earthsci.common.ui</td><td>Shared, reusable UI components</td></tr>

		<tr><td>au.gov.ga.earthsci.eclipse.extras</td><td>A copy of some internal Eclipse RCP components for use in the application</td></tr>
		<tr><td>au.gov.ga.earthsci.jface.extras</td><td>A copy of some internal JFace components for use in the application</td></tr>
		<tr><td>org.eclipse.ui.workbench.compatibility</td><td>Some adapters for working with the Workbench in an e4 application</td></tr>

		<tr><td>au.gov.ga.earthsci.injectable</td><td>Provides a mechanism for having arbitrary objects participate in the DI mechanism</td></tr>

		<tr><td>au.gov.ga.earthsci.intent</td><td>The Intent API</td></tr>

		<tr><td>au.gov.ga.earthsci.logging</td><td>Provides configuration to enable <a href="http://www.slf4j.org/">SLF4J</a> logging</td></tr>

		<tr><td>au.gov.ga.earthsci.catalog</td><td>The core Catalog API</td></tr>
		<tr><td>au.gov.ga.earthsci.catalog.tests</td><td>Tests for the core Catalog API</td></tr>
		<tr><td>au.gov.ga.earthsci.catalog.ui</td><td>The basic UI components for the Catalog API</td></tr>
		<tr><td>au.gov.ga.earthsci.catalog.ui.tests</td><td>Tests for the Catalog API UI components</td></tr>
		<tr><td>au.gov.ga.earthsci.catalog.dataset</td><td>A catalog implementation that reads legacy dataset.xml files</td></tr>
		<tr><td>au.gov.ga.earthsci.catalog.directory</td><td>A catalog implementation that reads from a local file system</td></tr>
		<tr><td>au.gov.ga.earthsci.catalog.wms</td><td>A catalog implementation that reads from <a href="http://www.opengeospatial.org/standards/wms">OGC WMS</a> services</td></tr>

		<tr><td>au.gov.ga.earthsci.layer.ui</td><td>Basic UI components for interacting with the Layer API</td></tr>
		<tr><td>au.gov.ga.earthsci.layer.ui.tests</td><td>Tests for the Layer UI components</td></tr>

		<tr><td>au.gov.ga.earthsci.bookmark</td><td>The core Bookmark API</td></tr>
		<tr><td>au.gov.ga.earthsci.bookmark.tests</td><td>Tests for the core Bookmark API</td></tr>
		<tr><td>au.gov.ga.earthsci.bookmark.ui</td><td>The basic UI components for the Bookmark API</td></tr>
		<tr><td>au.gov.ga.earthsci.bookmark.ui.tests</td><td>Tests for Bookmark API UI components</td></tr>

		<tr><td>au.gov.ga.earthsci.notification</td><td>The core Notification API</td></tr>
		<tr><td>au.gov.ga.earthsci.notification.tests</td><td>Tests for the core Notification API</td></tr>
		<tr><td>au.gov.ga.earthsci.notification.ui</td><td>The basic UI components for the Notification mechanism</td></tr>
		<tr><td>au.gov.ga.earthsci.notification.popup</td><td>A plugin that provides a popup notification receiver</td></tr>
		
		<tr><td>au.gov.ga.earthsci.model</td><td>The core 3D Model API</td></tr>
		<tr><td>au.gov.ga.earthsci.model.tests</td><td>Tests for the core 3D Model API</td></tr>
		<tr><td>au.gov.ga.earthsci.model.core</td><td>Basic implementations for the 3D Model API</td></tr>
		<tr><td>au.gov.ga.earthsci.model.core.tests</td><td>Tests for the basic 3D Model API implementations</td></tr>
		<tr><td>au.gov.ga.earthsci.model.ui</td><td>Basic UI components for the 3D Model API</td></tr>

		<tr><td>au.gov.ga.earthsci.worldwind</td><td>Extensions and utilities for the NASA WorldWind SDK, used to provided additional layer types etc.</td></tr>
		<tr><td>au.gov.ga.earthsci.worldwind.tests</td><td>Tests for the au.gov.ga.earthsci.worldwind plugin</td></tr>
	</tbody>
</table>

<br/>

<table>
	<thead><tr><td><b>Feature</b></td><td><b>Description</b></td></tr></thead>
	<tbody>
		<tr><td>au.gov.ga.earthsci.feature</td><td>The core feature of the EarthSci platform</td></tr>
		<tr><td>au.gov.ga.earthsci.product</td><td>The product feature of the EarthSci platform</td></tr>
		<tr><td>org.eclipse.rcp.minimal</td><td>A cut-down Eclipse RCP feature that removes unneeded plugins</td></tr>
	</tbody>
</table>

<a name="devenv"/>
## Development Environment ##
The following is the recommended development environment for the project.

### Required: ###
* Java 1.6+ (http://www.java.com)
* Eclipse IDE (http://www.eclipse.org/downloads/)
    * Kepler 4.3M6+ (http://download.eclipse.org/eclipse/downloads/)
    * Plugin Development Extensions (PDE) (http://www.eclipse.org/pde/)
    * Eclipse e4 Tools / CSS Spy (http://download.eclipse.org/e4/downloads/)
    * ICU4J Replacement plug-in (com.ibm.icu.base) (http://download.eclipse.org/tools/orbit/downloads/)
    * Eclipse Sapphire 0.7.0 (http://eclipse.org/sapphire/) - currently not released, pre-release update site available here: https://github.com/ga-m3dv/earthsci-sapphire-0.7.0-updatesite
* Apache Maven 3.0.4+ (http://maven.apache.org/)
* Apache Ant (http://ant.apache.org)
* Git (http://git-scm.com/)

### Recommended: ###
* Additional Eclipse IDE plugins 
    * Eclipse EGit (http://www.eclipse.org/egit/download/)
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

<a name="setupeclipse"/>
## Setting up in Eclipse ##

The source code for `ga-earthsci-rcp` is organised into a collection of Eclipse projects that can be easily imported. Eclipse can be downloaded [here](http://www.eclipse.org). Once you have obtained a copy of the source code, the following approaches can be used to setup the project within Eclipse.

### Using Eclipse without Git integration ###
This option is appropriate if you downloaded the source code as a zip archive or similar, or if you prefer to interact with Git through a command line or external client etc.

1. Within Eclipse, goto `File -> Import...`
2. Select "Import existing projects into workspace"
3. Click "Next"
4. Choose the `ga-worldwind-rcp` directory as the root folder
5. Select all of the projects
6. Click "Finish"
7. Repeat the above for each of the folders `plugins/`, `externals/`, `features/`.

This should import all of the projects into Eclipse and make them available via the package explorer etc.

### Using Eclipse with Git integration (EGit) ###
This option makes use of the EGit addon for Eclipse that provides tight integration with Git within the Eclipse environment. 

1. Install EGit (if not already installed). EGit is available through the Eclipse marketplace or [here](http://www.eclipse.org/egit/).
2. Within Eclipse, goto `Window -> Preferences -> Team -> Git -> Projects`
3. Ensure that "Auto share projects located in a Git repository" is selected
4. Import the `ga-earthsci-rcp` projects into Eclipse following the steps described above

You should now be able to interact with the Git repository (commit, merge, pull etc.) from within the Eclipse environment.

### Additional steps (Optional) ###
Once the projects have been imported into Eclipse there are some optional steps you can perform.

1. Setup working sets

    Eclipse uses the notion of 'working sets' to group related projects. We recommend the following working sets:
    * `ga-earthsci` - Contains the top-level project. Useful for editing the master POM and triggering product builds.
    * `ga-earthsci-plugins` - Contains all of the plugin projects within the `plugins/` folder
    * `ga-earthsci-features` - Contains all of the feature projects within the `features/` folder
    * `ga-earthsci-externals` - Contains all of the projects within the `externals/` folder
    
    Of course, this is just one of many groupings which may make sense for your development workflows. Feel free to setup your Eclipse workspace in any way that makes sense to you.

<a name="runeclipse"/>
## Running from Eclipse ##
The easiest way to run the application from within Eclipse is as a product, using the `au.gov.ga.earthsci.product` feature. Ensure you have the Plugin Developer Extensions (PDE) plugin installed.

### To launch (from within Eclipse): ###
1. Navigate to the `au.gov.ga.earthsci.product` feature (in the `features/` folder)
2. Double-click the product descriptor (`au.gov.ga.earthsci.application.product`). This should launch the product editor.
3. Under the `Testing` section, click **Synchronize configuration**
4. Then click **Launch an Eclipse application**

### Troubleshooting ##
Occasionally the run configuration generated by the Eclipse tooling will not work as expected (this can be to do with including optional dependencies that introduce conflicts at runtime). 

To resolve these, from the *Plugins* tab on the **Run Configurations** dialog, try deselecting all plugins and then selecting only the top-level plugins from the `EarthSci RCP` project before selecting *Add required plugins*.

If this still doesn't work, try manually selecting plugins to include.

See this FAQ section for more information: [[Developer-FAQ#running-the-project]].

<a name="buildmaven"/>
## Building from Maven ##
The `EarthSci RCP` project has been configured to use the [Apache Maven](http://apache.maven.org) build management system. It uses the [Eclipse Tycho plugin](http://www.eclipse.org/tycho/) to use Eclipse and OSGi metadata during a Maven build. This allows you to build the plugins, features and products outside the Eclipse IDE, which is useful for CI builds etc.

### Building the full product ###
To build the entire product suite, simply navigate to the root folder and run:

`>> mvn clean install` 

This will trigger a full build of every plugin and feature, and will create deployable products for each target environment. These artifacts will be installed into your local maven repository.

*Note*: It is recommended that a full build be conducted regularly to ensure that (a) the project still builds, and (b) that your local maven repository is regularly updated with changes. Always perform a full build before deploying a version of the application to production.

### Building individual features / plugins ###

Each individual plugin/feature project in the `EarthSci RCP` project contains a POM file that references `parent-pom.xml` located at the root level. 

Each project can be built individually using 

`>> mvn clean install` 

(or similar) from within the project folder. 

*Note*: Building individual projects may not pick up changes to other plugins etc. if they have not been installed into your local Maven repo. It is recommended that full builds be conducted regularly (see above).