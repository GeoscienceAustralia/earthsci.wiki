This page gives a summary of available extension points within the EarthSci platform and what they do. For more details on each, see the extension point schemas in the source code.

### Application look and feel ###

<dl>
<dt>au.gov.ga.earthsci.application.defaultTheme</dt>
<dd>Specify the ID of the theme to use on application startup. Note that this theme must have already been registered in the theme engine using the standard org.eclipse.e4.ui.css.swt.theme extension.</dd>

<dt>au.gov.ga.earthsci.application.iconReplacementProviders</dt>
<dd>Specify icon overrides for individual elements in the application model.</dd>
</dl>

### Bookmarks ###

<dl>
<dt>au.gov.ga.earthsci.bookmark.applicators</dt>
<dd>Register a bookmark property applicator that is able to apply the saved state of a bookmark property to the world.</dd>

<dt>au.gov.ga.earthsci.bookmark.creators</dt>
<dd>Register a class able to create specific types of bookmark properties from world and/or persisted state.</dd>

<dt>au.gov.ga.earthsci.bookmark.exporters</dt>
<dd>Register a class able to persist captured state stored in a specific type of bookmark property.</dd>

<dt>au.gov.ga.earthsci.bookmark.ui.propertyEditors</dt>
<dd>Register a class able to contribute an editor to the UI for a specific bookmark property type.</dd>
</dl>

### Catalogs ###

<dl>
<dt>au.gov.ga.earthsci.catalog.ui.labelProviders</dt>
<dd>Register a class able to provide labels and/or icons for nodes contributed by catalog providers.</dd>
</dl>

### Resource retrieval ###

<dl>
<dt>au.gov.ga.earthsci.core.retrieve.retrievers</dt>
<dd>Register a class that is able to retrieve a resource from supported URLs (e.g. HTTP, FTP etc.)</dd>
</dl>

### 3D Globe View ###

<dl>
<dt>au.gov.ga.earthsci.core.hudLayers</dt>
<dd>Register a heads up display layer to be added to the 3D Globe view toolbar.</dd>
</dl>

### Miscellaneous ###

<dl>
<dt>au.gov.ga.earthsci.core.xmlLoaders</dt>
<dd>Defines loaders/parsers for specific XML documents loaded through the Intent system.</dd>

<dt>au.gov.ga.earthsci.injectables</dt>
<dd>Add bindings and classes to the Eclipse dependency injection mechanism from outside the main application lifecycle manager</dd>
</dl>

### Intent system ###

<dl>
<dt>au.gov.ga.earthsci.intent.dispatchFilters</dt>
<dd>Allows intelligent handling of instances of domain objects, by mapping a handler implementation to particular types of domain objects.</dd>

<dt>au.gov.ga.earthsci.intent.filters</dt>
<dd>Allows specification of Intent filters, which link an intent handler implementation to a list of properties that can be matched on an Intent.</dd>

<dt>au.gov.ga.earthsci.intent.resourceLocators</dt>
<dd>A translator that is used to translate an Intent's URI to a URL where the Intent's resource can be located for retrieval.</dd>
</dl>

### Notifications ###

<dl>
<dt>au.gov.ga.earthsci.notification.receivers</dt>
<dd>Register a class that wishes to receive notifications issued to the NotificationManager.</dd>

<dt>au.gov.ga.earthsci.notification.categoryProviders</dt>
<dd>Register a class as a provider of notification categories (to extend available notification categories).</dd>
</dl>