This page lists FAQs and common issues encountered by developers. Have a quick look here before you create an issue of send an email, in case your problem has been encountered before.

## Building the project

### java.lang.OutOfMemoryError during Maven/tycho build
Sometimes the Tycho reactor build runs out of heap space during the build. This can usually be fixed by increasing the maximum heap size used by the JVM during a maven build.
```
>> set MAVEN_OPTS=-Xmx1024m
>> mvn clean install
```
If you are launching maven as an external tool within Eclipse, the MAVEN_OPTS variable can be set on the "Environment" tab of the run configuration.