This page gives a brief roadmap of development directions for the `EarthSci` platform. It includes major milestones and is intended to give some insight into the project priorities as we see them.

## 0.1	Milestone 1 (Quarter 4, 2012)
<table>
<thead>
<tr><td><b>ID</b></td><td><b>Name</b></td><td><b>Description</b></td>
</thead>

<tr>
<td>0.1.1</td>
<td>Initial RCP 3D viewport</td>
<td>
Create initial project with dependencies and basic 3D globe viewport
</td>
</tr>

<tr>
<td>0.1.2</td>
<td>Help mechanism</td>
<td>
Add help mechanism and support for contribution of help from plugins
</td>
</tr>

<tr>
<td>0.1.3</td>
<td>Layer tree model</td>
<td>
Develop hierarchical layer tree model with integration to WW model. Include support for persistence of tree state.
</td>
</tr>

<tr>
<td>0.1.4</td>
<td>Notification manager</td>
<td>
Develop central mechanism for reporting notifications to users and receiving feedback
</td>
</tr>

<tr>
<td>0.1.5</td>
<td>Progress manager</td>
<td>
Develop central mechanism for reporting and viewing progress of long running jobs
</td>
</tr>

<tr>
<td>0.1.6</td>
<td>Resource retrieval manager</td>
<td>
Develop a central extensible mechanism for retrieving and caching resources from arbitrary URLs
</td>
</tr>

<tr>
<td>0.1.7</td>
<td>Catalog model</td>
<td>
Develop a flexible catalog mechanism to replace the existing dataset.xml concept. Provide backwards support for existing dataset.xml mechanism.
</td>
</tr>

<tr>
<td>0.1.8</td>
<td>Layer support</td>
<td>
Migrate support for existing layer types to new platform.
</td>
</tr>

<tr>
<td>0.1.9</td>
<td>Miscellaneous features</td>
<td>
Migrate miscellaneous features to new platform
</td>
</tr>

<tr>
<td>0.1.10</td>
<td>UI Cleanup</td>
<td>
Implement the basic UI structure and clean up UI elements to achieve a cohesive interface
</td>
</tr>

</table>

## 0.2	Milestone 2 (Quarter 1, 2013)
<table>
<thead>
<tr><td><b>ID</b></td><td><b>Name</b></td><td><b>Description</b></td>
</thead>

<tr>
<td>0.2.1</td>
<td>Plugin manager</td>
<td>
Add a plugin manager to provide support for adding additional plugins to the configuration
</td>
</tr>

<tr>
<td>0.2.2</td>
<td>UI refinements</td>
<td>
Further refine the UI and add the ribbon device
</td>
</tr>

<tr>
<td>0.2.3</td>
<td>GA look-and-feel</td>
<td>
Develop a GA LAF plugin to theme a GA specific application
</td>
</tr>

<tr>
<td>0.2.4</td>
<td>Basic 3d model support</td>
<td>
Develop an abstract data model for 3D models and provide a reader for Gocad models
</td>
</tr>

<tr>
<td>0.2.5</td>
<td>OGC catalog support</td>
<td>
Add support for OGC catalog providers (WMS, WFS, CSW)
</td>
</tr>

<tr>
<td>0.2.6</td>
<td>User review</td>
<td>
Complete user testing
</td>
</tr>

<tr>
<td>0.2.7</td>
<td>UI refinement</td>
<td>
Implement changes to the UI as per user testing feedback
</td>
</tr>

</table>

## 0.3	Milestone 3 (Quarter 2, 2013)

<table>
<thead>
<tr><td><b>ID</b></td><td><b>Name</b></td><td><b>Description</b></td>
</thead>

<tr>
<td>0.3.1</td>
<td>Data import wizard</td>
<td>
Develop a wizard for importing data into the tool without the need to author an XML layer definition. Include the ability to save a layer definition file for portability.
</td>
</tr>

<tr>
<td>0.3.2</td>
<td>Migrate tiler tool</td>
<td>
Migrate the existing Tiler tool into the platform as a plugin to allow easy tileset generation
</td>
</tr>

<tr>
<td>0.3.3</td>
<td>Standalone distro wizard</td>
<td>
Develop a wizard to provide basic standalone distribution export functionality
</td>
</tr>

<tr>
<td>0.3.4</td>
<td>User testing</td>
<td>
Complete user testing
</td>
</tr>

<tr>
<td>0.3.5</td>
<td>UI refinement</td>
<td>
Implement changes to the UI as per user testing feedback
</td>
</tr>

</table>

# Future features
This section details future features to be implemented once the key development milestones have been reached. Each feature has been prioritised based on input from the core development team and feedback from stakeholders. These priorities are likely to evolve over time as business demand emerges for particular features.

<table>
<thead>
<tr><td><b>ID</b></td><td><b>Name</b></td><td><b>Description</b></td><td><b>Priority</b></td>
</thead>

<tr>
<td>001</td>
<td>Animator integration</td>
<td>
Migrate the current Animator tool onto the EarthSci platform as an optional plugin.
</td>
<td>2</td>
</tr>

<tr>
<td>002</td>
<td>Temporal data</td>
<td>
Add support for temporal data. This will include
<ul>
<li> developing a robust temporal data model
<li> developing a temporal tiled image data format
<li> adding UI elements to support navigating temporal data
<li> integrating temporal data into the animator tooling
</ul>
</td>
<td>1</td>
</tr>

<tr>
<td>003</td>
<td>NetCDF data</td>
<td>
Add support for NetCDF data, including support for common data profiles and the Common Data Model defined by UniData Common Data Model.
</td>
<td>2</td>
</tr>

<tr>
<td>004</td>
<td>Portable remote interface</td>
<td>
Migrate the existing remote controller interface to the EarthSci platform and refactor to provide support for Android remote controller device
</td>
<td>2</td>
</tr>

<tr>
<td>005</td>
<td>Data graph display</td>
<td>
For applicable data types add generation of basic graph displays of data from point, transect etc.
</td>
<td>3</td>
</tr>

<tr>
<td>006</td>
<td>Transect along line</td>
<td>
Add ability to transect the globe along a user defined line
</td>
<td>3</td>
</tr>

<tr>
<td>007</td>
<td>Animated layers</td>
<td>
Add support for animated / video layers that can be draped on the globe surface
</td>
<td>3</td>
</tr>

</table>