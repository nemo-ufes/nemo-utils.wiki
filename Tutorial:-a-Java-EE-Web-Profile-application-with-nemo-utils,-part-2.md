In this step we create the _AutoTrab_ project and set it up to use [nemo-utils](https://github.com/nemo-ufes/nemo-utils).


## Database creation and set-up

We will use JPA (Java Persistence API), one of the Java EE standards, persisting our objects in a relational database stored in the MySQL server. We need, therefore, to:

1. Create a database schema named `autotrab`;
2. Create a database user named `autotrab` with password `autotrab`;
3. Give user `autotrab` full permission for the schema `autotrab`.

To do that, use MySQL Workbench. Once you open it, connect to the server using the _root_ user (the administrator) and you should see a screen similar to the figure below. If you see an error message at the bottom of the screen indicating that a connection to the server could not be established, click on _Server > Startup/Shutdown_ and click the button to start the server.

![MySQL Workbench after connecting to the server as the root user.](https://raw.github.com/wiki/nemo-ufes/nemo-utils/images/tutorial-mysql-workbench-01.png)

To create the database, click the _Create a new schema_ button in the toolbar, indicated by the red arrow in the above figure. Fill in `autotrab` as _Schema Name_ and select _utf8 - default collation_ as _Default Collation_. Finally, click _Apply_ and then _Apply_ again to create the database schema.

Next, click on _Users and Privileges_ at the left-hand side of the Workbench's window and the _Administration - Users and Privileges_ tab should open (see figure below). Click on the _Add Account_ button and fill in the `autotrab` user information like shown in the figure below (the password, which is hidden in the figure, should be `autotrab` as well):

![Creating the autotrab user in MySQL Workbench.](https://raw.github.com/wiki/nemo-ufes/nemo-utils/images/tutorial-mysql-workbench-02.png)

Click _Apply_ and then switch to the _Schema Privileges_ section of the user details (see figure below). Click the _Add Entry_ button, choose the _Selected schema_ radio button and select _AutoTrab_ at the list of schemas. Click OK to go back to the _Schema Privileges_ screen, click the _Select "ALL"_ button to give the `autotrab` user all the necessary permissions over the `autotrab` schema and, finally, click _Apply_. The schema privileges configuration should end up like shown in the figure below:

![Setting up schema privileges for the autotrab user and the autotrab schema.](https://raw.github.com/wiki/nemo-ufes/nemo-utils/images/tutorial-mysql-workbench-03.png)

You can now close MySQL Workbench.


## Datasource configuration in WildFly

While we could configure JPA to connect to the database we have just created in a configuration file in our project, creating a datasource for it in WildFly allows us to use JTA (Java Transaction API), another standard from Java EE, which provides us with automatic transaction start/commit/rollback. 

To create a JTA datasource for _AutoTrab_ in WildFly, open the file `$WILDFLY_HOME/standalone/configuration/standalone.xml` and look for the tag `<subsystem xmlns="urn:jboss:domain:datasources:2.0">`. Inside this tag, there is a `<datasources>` tag which holds the configuration for the `java:jboss/datasources/ExampleDS` datasource that WildFly comes with. Next to it, add a datasource for the `autotrab` database in MySQL:

```xml
<datasource jndi-name="java:jboss/datasources/AutoTrab" pool-name="AutoTrabPool" enabled="true" jta="true" use-java-context="true">
	<connection-url>jdbc:mysql://localhost:3306/autotrab</connection-url>
	<driver>mysql</driver>
	<security>
		<user-name>autotrab</user-name>
		<password>autotrab</password>
	</security>
</datasource>
```

> March 27, 2016 update: newer versions of MySQL require that SSL is explicitly turned off for this set-up to work. If you're experiencing SSL troubles, try this connection URL instead: `jdbc:mysql://localhost:3306/autotrab?useSSL=false`. Thanks, [Claudenir](https://github.com/claudenirmf), for this information!

It's a good idea, at this point, to test if the MySQL driver and the data source were properly configured in WildFly. To do this, start the server from within Eclipse's _Servers_ view and verify that the console outputs no errors or exceptions. Instead, you should see messages similar to these (`...` indicates other messages in between):

```
INFO  [org.jboss.modules] (main) JBoss Modules version 1.3.3.Final
...
INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-5) JBAS010417: Started Driver service with driver-name = mysql
...
INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-6) JBAS010400: Bound data source [java:jboss/datasources/AutoTrab]
...
INFO  [org.jboss.as] (Controller Boot Thread) JBAS015874: WildFly 8.1.0.Final "Kenny" started in 5629ms - Started 190 of 239 services (81 services are lazy, passive or on-demand)

```


## Project creation and nemo-utils set-up in Eclipse

We are finally ready to move to Eclipse and start developing our application. The first step is to create the project under Eclipse and configured it to use [nemo-utils](https://github.com/nemo-ufes/nemo-utils). First, project creation, under the _Java EE_ perspective:

1. Click _File > New > Dynamic Web Project_;

2. As _Project name_, use `AutoTrab`. Make sure _WildFly 8.x_ is selected as _Target runtime_, then click _Next_ twice;

3. At the last step, check _Generate web.xml deployment descriptor_ and click Finish.


Since [nemo-utils](https://github.com/nemo-ufes/nemo-utils) is published in a Maven repository, we should setup _AutoTrab_ as a Maven project. Here's what you do:

1. Right-click the project and select _Configure > Convert to Maven Project_;

2. Fill in `br.ufes.inf.nemo` in the _Group Id_ field and `autotrab` in the _Artifact Id_ field, then click _Finish_.


If your Maven installation and your Eclipse installation all agree on the Java version to use, everything should be error-free at this point. If Maven thinks for some reason your project should use a version of Java older than the one you'd like, then you might have to fix things. Under Eclipse's preferences, visit _Java > Installed JREs_ and make sure there is a Java 7 (or 8) JRE installed. Then at _Java > Installed JREs > Execution Environments_ make sure _JavaSE-1.7_ (or _1.8_) points to the Java 7 (or 8) JRE. Finally, if you open the `pom.xml` file that Maven created in your project and switch to the source code view at the _pom.xml_ tab, you should have the value `1.7` (or `1.8`) for both `<source>` and `<target>` under the `<configuration>` for the `maven-compiler-plugin` artifact. Oh, by the way, you should study [Maven](http://maven.apache.org) once you have the time. :)


Now we set up [nemo-utils](https://github.com/nemo-ufes/nemo-utils) as a dependency:

1. Open the `pom.xml` file, switch to the source code view (the _pom.xml_ tab) and add the following contents above the `<build>` tag:

	```xml
	<repositories>
		<repository>
			<releases>
				<enabled>true</enabled>
				<updatePolicy>always</updatePolicy>
				<checksumPolicy>fail</checksumPolicy>
			</releases>
			<id>br.ufes.inf.nemo</id>
			<name>Nemo/Ufes Maven2 Repository</name>
			<url>http://dev.nemo.inf.ufes.br/maven2/</url>
			<layout>default</layout>
		</repository>
	</repositories>
	```
	
2. Switch to the _Dependencies_ tab and, at the _Dependencies_ section, click the _Add..._ button;

3. At _Group Id_, fill in `br.ufes.inf.nemo`, at _Artifact Id_, fill in `nemo-utils-jee-wp`, at the _Version_ field, fill in `1.1`, then click OK;

4. Save the `pom.xml` file;

5. Finally, right-click your project, and select _Maven > Update Project..._, clicking _OK_ at the window that shows up.

At this point, your project should be error-free, and if you open _Java Resources > Libraries > Maven Dependencies_ you should see two JARs: `nemo-utils-jee-wp-1.1.jar` and `primefaces-5.1.jar`.



## Testing the application

To make sure everything is in order before we actually start developing the application, deploy and test it:

1. Double-click _Deployment Descriptor: AutoTrab_ to open the `web.xml` configuration file and remove all `<welcome-file>` entries except the one with `index.html` as its contents;

2. Right-click _WebContent_ and select _New > HTML File_. Fill in `index.html` as _File name_ and click _Next_;

3. Select _New HTML File (4.01 strict)_ from the list of _Templates_ and click _Finish_;

4. Write whatever you want at the title and the body of the page, just so we know it's working. Save the file;

5. Open the _Servers_ view, right-click the WildFly server and choose _Add and Remove..._. Move the _AutoTrab_ project from the _Available_ list to the _Configured_ list and click _Finish_;

6. Start the WildFly server and open [http://localhost:8080/AutoTrab/](http://localhost:8080/AutoTrab/) -- your `index.html` page should be shown.

Next: [[prepare the layout and create the home page|Tutorial: a Java EE Web Profile application with nemo utils, part 3]]
