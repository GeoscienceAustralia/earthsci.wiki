*Catalogs* are a core concept of the `EarthSci` platform. 

The basic premise of the 'catalog' mechanism is to provide an abstraction over data sources of different types. The abstraction has been designed to support as many hierarchical style data sources as possible. This abstraction can then be presented to the user in a seamless, coherent view which gives them access to the data.

## Requirements
This section details some of the requirements around the catalogs mechanism. Not all of these have been implemented yet, but they should be regarded as the blueprint of desired functionality.

### 1. Support for multiple data sources
The catalog mechanism should provide the ability to access multiple disparate data sources of different types. These should be presented to the user in a coherent seamless manner.

<table>
<thead>
<tr style="font-weight: bold; background-color: #dddddd;">
<td>Source</td><td>Priority</td><td>Description</td><td>Notes</td><td>Issue</td>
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
</tbody>
</table>

## Design

