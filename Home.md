redlinerpm-maven-plugin is a maven plugin for packaging a maven project in to one or more RPM packages.

The plugin uses the Redline RPM Java library, which is a Java based operating system agnostic package
available from the Central repository.

The plugin is also available via the Maven Central repository, making it easy to integrate in to
any existing maven project without having to download and install the plugin manually.

In summary, the plugin is capable of the following;
 * packaging a maven projects output files in to one or more RPM package files
 * associating the RPM package files with appropriate RPM parameters, including name, version, release, dependencies,
   conflicts, obsoletes, 
 * RPM package signing
 * event scripts and triggers
 * operating system agnostic

Checkout out the [[configuration documentation|Configuration]] on how to apply the plugin to your maven project.
