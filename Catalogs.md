*Catalogs* are a core concept of the `EarthSci` platform. 

The basic premise of the 'catalog' mechanism is to provide an abstraction over data sources of different types. The abstraction has been designed to support as many hierarchical style data sources as possible. This abstraction can then be presented to the user in a seamless, coherent view which gives them access to the data.

## Requirements
This section details some of the requirements around the catalogs mechanism. Not all of these have been implemented yet, but they should be regarded as the blueprint of desired functionality.

### 1. Support for multiple data sources
The catalog mechanism should provide the ability to access multiple disparate data sources of different types. These should be presented to the user in a coherent seamless manner.

The following table enumerates some of the possible data for the catalog mechanism. Not all of these will be supported initially, but the design should be flexible enough to allow easy extension including contribution from plugins.

<table>
<thead>
<tr>
<td><b>Source</b></td><td><b>Priority</b></td><td><b>Description</b></td><td><b>Notes</b></td><td><b>Issue</b></td>
</tr>
</thead>
<tbody>

<tr>
<td>Legacy dataset.xml</td>
<td>1</td>
<td>
The existing 3D Data Viewer uses a simple hierarchical XML file format to describe data sources. This format should be supported going forward, but may be deprecated.
</td>
<td>Ideally a schema will be created for the legacy format to allow easy validation.</td>
<td></td>
</tr>

<tr>
<td>File System</td>
<td>1</td>
<td>
Connect to a folder in a local file system and have the layer definition files (and other supported formats) in the folder hierarchy below that folder discovered and enumerated automatically.
</td>
<td></td>
<td></td>
</tr>

<tr>
<td>OGC CSW</td>
<td>2</td>
<td>
Connect to an existing CSW service and have the available layer hierarchy appear in the catalog tree.
</td>
<td></td>
<td></td>
</tr>

<tr>
<td>OGC WMS / WFS / WCS</td>
<td>1</td>
<td>
Connect to an existing WMS/WFS/WCS service and have available layers appear in the catalog tree.
</td>
<td></td>
<td></td>
</tr>

<tr>
<td>GOCAD project</td>
<td>1</td>
<td>
Connect to a GOCAD project file and have the project hierarchy appear in the catalog tree.
</td>
<td></td>
<td></td>
</tr>

<tr>
<td>GeoModeller project</td>
<td>2</td>
<td>
Connect to a Geomodeller project and have it's contents appear in the catalog tree.
</td>
<td></td>
<td></td>
</tr>

<tr>
<td>NetCDF and Common Data Model (CDM)</td>
<td>2</td>
<td>
Connect to data readable by the Unidata NetCDF library
</td>
<td><a href="http://www.unidata.ucar.edu/software/netcdf-java/documentation.htm">http://www.unidata.ucar.edu/software/netcdf-java/documentation.htm</a></td>
<td></td>
</tr>

</tbody>
</table>

### 2. Lazy load catalog elements
Where appropriate, the catalog mechanism should lazy load child nodes as the user expands the tree elements. This will help ensure network bandwidth is not consumed loading data the user never sees.

### 3. Reload of catalog elements
The user should be able to trigger a reload of a catalog tree below a selected node. This should refresh child nodes and metadata as appropriate.

### 4. View catalog metadata
It should be possible to view metadata associated with any node in the catalog tree. This metadata should be appropriate to the underlying data source.

## Design

