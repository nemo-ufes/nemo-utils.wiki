Welcome to the tutorial "a Java EE Web Profile application with [nemo-utils](https://github.com/nemo-ufes/nemo-utils)". In this tutorial, we start from scratch and give step-by-step instructions on how to use many of the features present in  [nemo-utils](https://github.com/nemo-ufes/nemo-utils).

The running example for this tutorial is _AutoTrab_, a system which helps professors manage assignments students need to deliver.



## Tool installation and configuration

The following tools and versions were used in this tutorial:

* Java SE Development Kit 7 ([download](http://www.oracle.com/technetwork/java/javase/downloads/java-se-jdk-7-download-432154.html));
* Eclipse IDE for Java EE Developers, codename Kepler (version 4.3) ([download](http://www.eclipse.org/downloads/));
* WildFly 8, certified Java EE 7 ([download](http://wildfly.org/downloads/));
* MySQL Community Server 5.6 ([download](http://dev.mysql.com/downloads/mysql/));
* MySQL Workbench 6 ([download](http://dev.mysql.com/downloads/tools/workbench/));
* MySQL Connector/J JDBC Driver v5.1.30 ([download](http://dev.mysql.com/downloads/connector/j/)).

Installation instructions vary according to operating system (Linux, MacOS or Windows), therefore we have not included detailed, step-by-step instructions on how to install these tools. In general, for Eclipse and WildFly it's enough to unpack them somewhere in your hard drive. We'll refer to the folder where you unpacked these tools as `$ECLIPSE_HOME` and `$WILDFLY_HOME`, respectively. The JDK and the MySQL server and workbench can be installed using an install wizard downloaded from their website or through your system's package manager (e.g.: `apt-get` in [Ubuntu Linux](http://www.ubuntulinux.com) or any other [Debian](http://www.debian.org)-based distributions). Finally, the Connector/J driver will be used during WildFly's configuration.


### Set-up Eclipse to work with WildFly

To deploy our application in WildFly during development more easily, it's recommended to integrate the IDE Eclipse with the application server WildFly. This is done through JBoss Tool, which can be installed through the following steps:

1. Open Eclipse;
2. Click on _Help > Install New Software..._;
3. In the _Work with_ field, fill in `http://download.jboss.org/jbosstools/updates/stable/kepler/` and press Enter;
4. Wait for the plug-in list to be populated;
5. Select the items _JBoss Web_ and _Java EE Development  > JBossAS Tools_, restarting Eclipse at the end of the process.


With JBoss Tools installed, after Eclipse is restarted switch to the Java EE perspective if not already in it (click on _Window > Open Perspective > Other..._ and select _Java EE_) and open the _Servers_ view (if not available at the bottom part of the perspective, click on _Window > Show View > Servers_). If you just installed Eclipse, the _Servers_ view should be empty. Right-click its blank contents and select _New > Server_. Follow the wizard, selecting _WildFly 8.0_ as the server type and pointing it to `$WILDFLY_HOME` when asked for the server's directory.

At the end of the wizard, the WildFly server should be at the _Servers_ view. Right-clicking on it allows you to start, stop, restart the server. Try starting the server and if everything is OK you should see as the last message in the _Console_ view something like shown below. Then open http://localhost:8080/ and you should see WildFly's welcome page.

```
WildFly 8.0.0.Final "WildFly" started in 5122ms - Started 183 of 232 services (80 services are lazy, passive or on-demand)
```

A note about Java 8: if you have already updated your JRE/JDK to Java SE 8, WildFly 8.0 will not start correctly. I'm not sure if it's a WildFly issue or a JBoss Tools/Eclipse issue, but the fact is you'll get exceptions at the _Console_ view and the server won't work. To fix it, configure the server to run under a JDK 7 you should also have installed (if you don't, install it). To do this configuration, in the _Servers_ view double-click the WildFly server entry to open its configurations. Then, click the _Runtime Environment_ link (under _General Information_) and select an appropriate JRE (Java Runtime Environment).


### Set-up WildFly to connect to MySQL

WildFly comes with an [H2 Database](http://www.h2database.com) driver configured. In this tutorial, however, we use MySQL, so we need to add its driver to WildFly's configuration. Follow these steps to do it:

1. In the folder `$WILDFLY_HOME/modules`, create the following directory structure: `com/mysql/main` (we are using `/` to separate sub-directories; Windows users should replace it with `\`);

2. Unpack the MySQL Connector/J JDBC Driver you downloaded earlier and copy the file `mysql-connector-java-5.1.30-bin.jar` to the newly created folder `$WILDFLY_HOME/modules/com/mysql/main`. If you downloaded a different version of Connector/J, adjust the name accordingly;

3. Still at `$WILDFLY_HOME/modules/com/mysql/main`, create a file named `module.xml` with the following contents (again if you downloaded a different version of Connector/J, adjust the name accordingly):
	
	```xml
	<?xml version="1.0" encoding="UTF-8"?>
	<module xmlns="urn:jboss:module:1.1" name="com.mysql">
		<resources>
			<resource-root path="mysql-connector-java-5.1.30-bin.jar"/>
		</resources>
		<dependencies>
			<module name="javax.api"/>
		</dependencies>
	</module>
	```
	
4. Now open the file `$WILDFLY_HOME/standalone/configuration/standalone.xml` and look for the tag `<subsystem xmlns="urn:jboss:domain:datasources:2.0">`. Inside this tag, locate `<datasources>` and then `<drivers>`. You should find the H2 Database driver configuration there. Next to it, add the configuration for MySQL Connector/J, as following:

	```xml
	<driver name="mysql" module="com.mysql">
		<driver-class>com.mysql.jdbc.Driver</driver-class>
	</driver>
	```

You should now be ready to develop a Java EE project in Eclipse, deploying it in WildFly and configuring it to use MySQL database for persistence. The above steps need to be done just once for all projects which will use these tools. In the next step we start _AutoTrab_ with some project-specific configurations.



Next: [[create and configure the project in Eclipse|Tutorial: a Java EE Web Profile application with nemo utils, part 2]]