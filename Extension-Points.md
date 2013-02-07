This page gives a summary of available extension points within the EarthSci platform and what they do. For more details on each, see the extension point schemas in the source code.

### Notifications ###

<dl>
<dt>au.gov.ga.earthsci.notification.receiver</dt>
<dd>Register a class that wishes to receive notifications issued to the NotificationManager.</dd>

<dt>au.gov.ga.earthsci.notification.categoryProvider</dt>
<dd>Register a class as a provider of notification categories (to extend available notification categories).</dd>
</dl>

### Resource retrieval ###

<dl>
<dt>au.gov.ga.earthsci.core.retrieve.retriever</dt>
<dd>Register a class that is able to retrieve a resource from supported URLs (e.g. HTTP, FTP etc.)</dd>
</dl>

### Catalogs ###
<dl>
<dt>au.gov.ga.earthsci.core.model.catalog.provider</dt>
<dd>Register a class that is able to load a catalog tree structure from a provided source URI.</dd>

<dt>au.gov.ga.earthsci.application.catalogTreeLabelProvider</dt>
<dd>Register a class able to provide labels and/or icons for nodes contributed by catalog providers.</dd>
</dl>

### Bookmarks ###

<dl>
<dt>au.gov.ga.earthsci.bookmark.applicator</dt>
<dd>Register a bookmark property applicator that is able to apply the saved state of a bookmark property to the world.</dd>

<dt>au.gov.ga.earthsci.bookmark.creator</dt>
<dd>Register a class able to create specific types of bookmark properties from world and/or persisted state.</dd>

<dt>au.gov.ga.earthsci.bookmark.exporter</dt>
<dd>Register a class able to persist captured state stored in a specific type of bookmark property.</dd>

<dt>au.gov.ga.earthsci.application.bookmarkPropertyEditor</dt>
<dd>Register a class able to contribute an editor to the UI for a specific bookmark property type.</dd>
</dl>

### 3D Globe View ###

<dl>
<dt>au.gov.ga.earthsci.hud</dt>
<dd>Register a heads up display layer to be added to the 3D Globe view toolbar.</dd>
</dl>

### Look and feel ###

<dl>
<dt>au.gov.ga.earthsci.application.defaultTheme</dt>
<dd>Specify the ID of the theme to use on application startup. Note that this theme must have already been registered in the theme engine using the standard org.eclipse.e4.ui.css.swt.theme extension.</dd>

<dt>au.gov.ga.earthsci.application.iconReplacementProvider</dt>
<dd>Specify icon overrides for individual elements in the application model.</dd>
</dl>

### Miscellaneous ###

<dl>
<dt>au.gov.ga.earthsci.injectable</dt>
<dd>Add bindings and classes to the Eclipse dependency injection mechanism from outside the main application lifecycle manager</dd>
</dl>