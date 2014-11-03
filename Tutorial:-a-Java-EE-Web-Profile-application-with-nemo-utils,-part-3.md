In this step we develop a simple CRUD (Create, Retrieve, Update and Delete) functionality in the _AutoTrab_ project using [nemo-utils](https://github.com/nemo-ufes/nemo-utils)'s mini CRUD framework.


## JSF and Facelets

We begin by creating a starting page in JSF (JavaServer Pages), using a template in Facelets. To configure JSF in our project, right-click on it and open its properties. Then, open _Project Facets_, uncheck _JavaServer Faces_ and click _Apply_. Then, check _JavaServer Faces_ back again so the _Further configuration available..._ link shows up. Click on it to view the project's JSF configuration. Make sure that:

* The _Type_ field is set to _Library Provided by Target Runtime_;
* The _URL Mapping Patterns_ field lists `*.faces`, which configures JSF to deal with any URL that ends up in `.faces`.

Click OK, then OK again to go back to the workspace. At this point, your `WebContent/WEB-INF/web.xml` file should look similar to this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://xmlns.jcp.org/xml/ns/javaee" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd" id="WebApp_ID" version="3.1">
  <display-name>AutoTrab</display-name>
  <welcome-file-list>
    <welcome-file>index.html</welcome-file>
  </welcome-file-list>
  <servlet>
    <servlet-name>Faces Servlet</servlet-name>
    <servlet-class>javax.faces.webapp.FacesServlet</servlet-class>
    <load-on-startup>1</load-on-startup>
  </servlet>
  <servlet-mapping>
    <servlet-name>Faces Servlet</servlet-name>
    <url-pattern>*.faces</url-pattern>
  </servlet-mapping>
</web-app>
```

Whereas your `WebContent/WEB-INF/faces-config.xml` file should be similar to this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<faces-config
    xmlns="http://xmlns.jcp.org/xml/ns/javaee"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-facesconfig_2_2.xsd"
    version="2.2">

</faces-config>
```

Now that JSF is configured, we add the template. From the [Templated](http://templated.co) website, we obtained a free CSS template called [emerald](http://templated.co/emerald2) and adapted it to be applied through Facelets. The result is zipped in the file [tutorial-part03-resources.zip](https://raw.github.com/wiki/nemo-ufes/nemo-utils/files/tutorial-part03-resources.zip). Download and unpack this file, then copy the `resources` folder into the `WebContent` folder of your project.

Here's the general structure of this folder:

* `scripts`: client-side scripts (i.e., JavaScript);
* `templates`: Facelets templates that can be applied to your WebApp (you can add more than one if you'd like to give users the option of switching, for example);
* `templates/default/icons`: icons of the default template, used with JSF buttons, menus and such;
* `templates/default/images`: images of the default template; 
* `templates/default/stylesheets`: CSS style sheets of the default template;
* `templates/default/decorator.xhtml`: the main template file, with the decoration applied to all pages;
* `templates/default/form*.xhtml`: form and form field decorations, mini-templates done in Facelets to reuse code that is useful in HTML forms (e.g., validation).

Of course, many of these files should be customized to each specific application. We will do just the minimal amount of customization by opening the file `templates/default/decorator.xhtml` and replacing occurrences of `NemoUtils` with `AutoTrab` so our layout shows the proper name of the application.

Next, we 





Right-click Java Resources > src, New > Package, Name = br.ufes.inf.nemo.autotrab

Copy faces.properties and messages.properties to this package.

Open WebContent > WEB-INF > faces-config.xml, Source tab, add:

<application>
	<!-- Defines the resource bundle that contains the standard JSF messages (overriding the ones provided). -->
	<message-bundle>br.ufes.inf.nemo.autotrab.faces</message-bundle>

	<!-- Loads resource bundles for i18n messages and assigns names to them. -->
	<resource-bundle>
		<base-name>br.ufes.inf.nemo.autotrab.messages</base-name>
		<var>msgs</var>
	</resource-bundle>

	<!-- Defines the default locale. -->
	<locale-config>
		<default-locale>en-US</default-locale>
	</locale-config>
</application>


Change index.html:

<html>
<head><meta http-equiv="refresh" content="0;url=index.faces"></head>
</html>


Right-click WebContent > New > File > File name = index.xhtml > Contents:

<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<ui:composition xmlns="http://www.w3.org/1999/xhtml"
                xmlns:ui="http://java.sun.com/jsf/facelets"
                xmlns:f="http://java.sun.com/jsf/core"
                xmlns:h="http://java.sun.com/jsf/html"
                xmlns:p="http://primefaces.org/ui"
                template="/resources/templates/default/decorator.xhtml">

	<ui:define name="title"><h:outputText value="#{msgs['title.home']}" /></ui:define>

	<ui:define name="body">
		<h1><h:outputText value="#{msgs['title.home']}" /></h1>
		
		<p>Work in progress...</p>
	</ui:define>
</ui:composition>


********** Open messages.properties, add title.home there.


Next: [[implement a basic CRUD feature|Tutorial: a Java EE Web Profile application with nemo utils, part 4]]
