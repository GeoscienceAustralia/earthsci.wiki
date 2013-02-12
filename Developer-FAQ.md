This page lists FAQs and common issues encountered by developers. Have a quick look here before you create an issue of send an email, in case your problem has been encountered before.

Contents:

<ul>
 <li><a href="#building">Building the project</a></li>
 <li><a href="#running">Running the project</a></li>
</ul>

<a name="building"/>
## Building the project

### java.lang.OutOfMemoryError during Maven/tycho build
Sometimes the Tycho reactor build runs out of heap space during the build. This can usually be fixed by increasing the maximum heap size used by the JVM during a maven build.
```
>> set MAVEN_OPTS=-Xmx1024m
>> mvn clean install
```
If you are launching maven as an external tool within Eclipse, the MAVEN_OPTS variable can be set on the "Environment" tab of the run configuration.

<a name="running"/>
## Running the project

### "No application ID found" exception on startup
This usually occurs when running from within Eclipse with a mis-configured run configuration - usually the result of missing plugins in the run config.

1. Open the run configuration dialog ``Run->Run configurations``
2. Select the run configuration for the product
3. Navigate to the plugins tab
4. Click "Validate Plug-ins"

This will show any missing plugins needed to launch the application. You can either manually fix the configuration by selecting the missing plugins, or you can try "Add Required Plug-ins" to automatically resolve mandatory plugins.

This process can be a bit fiddly to get right, but once setup will require little change.