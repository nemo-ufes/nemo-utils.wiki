In this step we develop a simple CRUD (Create, Retrieve, Update and Delete) functionality in the _AutoTrab_ project using [nemo-utils](https://github.com/nemo-ufes/nemo-utils)'s mini CRUD framework.


## The WebApp architecture

[nemo-utils](https://github.com/nemo-ufes/nemo-utils)'s mini CRUD framework is built for use in WebApps that follow a three-tier architecture as shown in the figure below.

![Proposed architecture for the AutoTrab web application.](https://raw.github.com/wiki/nemo-ufes/nemo-utils/images/tutorial-webapp-architecture.png)

At the **Presentation Tier**, the **View** is composed of Web pages and related resources. In the previous step, we used Facelets to apply a template to our starting page (and will continue to do so with other pages). In this package we will also use [Primefaces](http://www.primefaces.org), a JSF framework that offers a [large set of components](http://www.primefaces.org/showcase/index.xhtml) to assemble web forms and such.

The **Control** package contains JSF Managed Beans, which are classes responsible for establishing the communication between "the Java world" and "the Web world": JSF Web pages at the **View** refer to attributes and methods of JSF Beans at the **Control** using an Expression Language (EL), allowing the users to send and obtain data from the WebApp using a Web interface.

At the **Business Tier**, the **Application** and **Domain** packages implement the business rules independently of the presentation and persistence technologies. In **Domain** we have the Entity (persistent) classes that represent elements of the domain of the problem (in this case, students, classes, assignments, etc.), whereas in **Application** there are Session EJBs which implement the Use Cases of the system.

Finally, the **Data Access Tier** is composed of a single package, **Persistence**, which is where the [Data Access Objects](http://en.wikipedia.org/wiki/Data_access_object) are. The DAOs are responsible for storing, retrieving and deleting data from the domain entities in the data storage (in our case, the MySQL database) and uses JPA to do it through [Object/Relational Mapping](http://en.wikipedia.org/wiki/Object-relational_mapping).

The dependencies between the three tiers -- **Control** depends on **Application** to execute the system's use cases upon user request and, in its turn, **Application** depends on **Persistence** to store data in the database -- are satisfied by CDI, which, along with JSF, EJBs and JPA, is part of Java EE.

In this step of the tutorial, we will implement a simple CRUD functionality going through each of the packages of the above architecture. But first, as usual, some configuration.


## Configure JPA

We begin by configuring JPA in our project: right-click on it and open its properties. Then, open _Project Facets_, check _JPA_ and click OK. A new element called `JPA Content` should appear under your project. Expand it, open `JPA Content/persistence.xml` and switch to the _Source_ tab of the editor. You should see the element `<persistence-unit name="AutoTrab">`. Add the following configuration inside it:

```
<provider>org.hibernate.ejb.HibernatePersistence</provider>
<jta-data-source>java:/jboss/datasources/AutoTrab</jta-data-source>
<class>br.ufes.inf.nemo.util.ejb3.persistence.PersistentObjectSupport</class>
<properties>
	<!-- Properties for Hibernate -->
	<property name="hibernate.hbm2ddl.auto" value="update" />
	<property name="hibernate.show_sql" value="true" />
	<property name="hibernate.format_sql" value="true" />
</properties>
```

This file is telling JPA the following:

* Use [Hibernate](http://hibernate.org) as JPA implementation -- which we don't need to worry about, because it's provided by WildFly. When using different application servers (or different JPA implementation) you need to make sure it's provided or add it yourself;
* Store and retrieve data from the database we created in [[step 2|Tutorial: a Java EE Web Profile application with nemo utils, part 2]] of this tutorial, which was given the name `jboss/datasources/AutoTrab`;
* Consider as persistent the class `PersistentObjectSupport` and all of its subclasses. This class belongs to [nemo-utils](https://github.com/nemo-ufes/nemo-utils) and is used as superclass of all domain classes in our application, so all of them are considered persistent;
* Configure Hibernate to (a) automatically generate the database schema based on the persistent entity classes; (b) show the SQL commands it sends to the database; and (c) format these commands as they are shown for easier reading.

With JPA properly configured, we start implementing our feature with the domain class.


## The domain


---------------------------------------

**Work in progress**

---------------------------------------

Right-click `src` > _New_ > _Class_. _Package_ = `br.ufes.inf.nemo.autotrab.domain`, _Name_ = `Semester`, _Superclass_ = `br.ufes.inf.nemo.util.ejb3.persistence.PersistentObjectSupport` (write `POS`, hit Ctrl+Space and search for it in the list) > _Finish_

Add `@Entity` to the class and the following attributes:

```
private Integer year;

private Integer number;

@Temporal(TemporalType.DATE)
private Date startDate;

@Temporal(TemporalType.DATE)
private Date endDate;
```

Right-click blank space > _Source_ > _Generate getters and setters_ > _Select All_ > _OK_.

We have to implement `Comparable<Semester>` to use it in the Crud:

```
@Override
public int compareTo(Semester o) {
	if (year == null) return 1;
	if (o.year == null)	return -1;
	int cmp = year.compareTo(o.year);
	if (cmp != 0)	return cmp;
	
	if (number == null) return 1;
	if (o.number == null) return -1;
	cmp = number.compareTo(o.number);
	if (cmp != 0) return cmp;

	return uuid.compareTo(o.uuid);
}
```

Start the server. Afterwards, check MySQL again. The Semester table should be there.






## A Crud

First, the static metamodel. Right-click `Java Resources/src/br.ufes.inf.nemo.autotrab.domain` > _New_ > _Class_. _Name_ = `Semester_`, _Superclass_ = `br.ufes.inf.nemo.util.ejb3.persistence.PersistentObjectSupport_` (again: write POS, ctrl+space, etc...)

Add `@StaticMetamodel(Semester.class)` to the class and the following attributes:

```
public static volatile SingularAttribute<Semester, Integer> year;
public static volatile SingularAttribute<Semester, Integer> number;
public static volatile SingularAttribute<Semester, Date> startDate;
public static volatile SingularAttribute<Semester, Date> endDate;
```


Second, the DAO. Right-click `Java Resources/src/br.ufes.inf.nemo.autotrab.domain` > _New_ > _Interface_. Change _Package_ to `br.ufes.inf.nemo.autotrab.persistence`, _Name_ = `SemesterDAO`. In _Extended interfaces_, click _Add..._ and add `br.ufes.inf.nemo.util.ejb3.persistence.BaseDAO<br.ufes.inf.nemo.autotrab.domain.Semester>` (again: ctrl+space is your friend). Mark the interface as a `@Local` EJB.

Then, Right-click `Java Resources/src/br.ufes.inf.nemo.autotrab.persistence` > _New_ > _Class_. _Name_ = `SemesterJPADAO`, _Superclass_ = `br.ufes.inf.nemo.util.ejb3.persistence.BaseJPADAO<br.ufes.inf.nemo.autotrab.domain.Semester>`. In _Extended interfaces_, click _Add..._ and add `br.ufes.inf.nemo.autotrab.persistence.SemesterDAO`. Mark the class as `@Stateless`, add the annotated attribute `@PersistenceContext private EntityManager entityManager;`, have `getDomainClass()` return `Semester.class` and `getEntityManager()` return `entityManager`. Your basic DAO (no queries) is done.


Third, the service. Right-click `Java Resources/src/br.ufes.inf.nemo.autotrab.domain` > _New_ > _Interface_. Change _Package_ to `br.ufes.inf.nemo.autotrab.application`, _Name_ = `ManageSemestersService`. In _Extended interfaces_, click _Add..._ and add `br.ufes.inf.nemo.util.ejb3.application.CrudService<br.ufes.inf.nemo.autotrab.domain.Semester>`. Mark the interface as a `@Local` EJB.

Then, Right-click `Java Resources/src/br.ufes.inf.nemo.autotrab.application` > _New_ > _Class_. _Name_ = `ManageSemestersServiceBean`, _Superclass_ = `br.ufes.inf.nemo.util.ejb3.application.CrudServiceBean<br.ufes.inf.nemo.autotrab.domain.Semester>`. In _Extended interfaces_, click _Add..._ and add `br.ufes.inf.nemo.autotrab.application.ManageSemestersService`. Mark the class as `@Stateless`, add the annotated attribute `@EJB private SemesterDAO semesterDAO;`, have `getDAO()` return `semesterDAO` and `createNewEntity()` return `new Semester()`.  Your basic service class (no validation) is done.


Fourth, the controller. Right-click `Java Resources/src/br.ufes.inf.nemo.autotrab.domain` > _New_ > _Class_. Change _Package_ to `br.ufes.inf.nemo.autotrab.controller`, _Name_ = `ManageSemestersController`, _Superclass_ = `br.ufes.inf.nemo.util.ejb3.controller.CrudController<br.ufes.inf.nemo.autotrab.domain.Semester>`. Annotate the class with `@Named @SessionScoped`. Add the annotated attribute `@EJB private ManageSemestersService manageSemestersService;`, have `createNewEntity()` return `new Semester()`, `getCrudService()` return `manageSemestersService` and `initFilters()` have the following code:

```
addFilter(new SimpleFilter("manageSemesters.filter.byYear", "year", getI18nMessage("msgs", "manageSemesters.text.filter.byYear")));
```

Also, add a constructor to the class, with the following code:

```
public ManageSemestersController() {
	viewPath = "/manageSemesters/";
	bundleName = "msgs";
}
```

Then open `Java Resources/src/br.ufes.inf.nemo.autotrab/messages.properties` and add:

```
manageSemesters.text.filter.byYear = by year
```


Finally, the web pages. Right-click `WebContent` > _New_ > _Folder_. _Folder name_ = `manageSemesters`. Copy `list.xhtml` and `form.xhtml` to it. Using Eclipse's _Edit_ > _Find/Replace..._ feature and checking the options _Case sensitive_ and _Wrap search_, perform the following replacements:

* `${Entities}` -> `Semesters`
* `${attribute}` -> `year`

In `list.xhtml`, locate the `<p:column />` tag for the `year` attribute. Copy and paste it to create columns for `number` and `startDate`. For the `startDate`, use the following:

```
<h:outputFormat value="#{entity.startDate}">
	<f:convertDateTime type="both" pattern="#{msgs['format.datetime.java']}" />
</h:outputFormat>
```


In `form.xhtml`, locate `<h:panelGroup id="yearField" />` and replicate it for `number`, `startDate` and `endDate`. If you prefer, copy from the original `form.xhtml` to _Find/Replace_ `${attribute}` with the field name (don't forget `${Entities}`!). For `startDate` and `endDate`, 

* change `p:inputText` to `p:inputMask`, 
* add attribute `mask="#{msgs['format.date.primefaces']}"`, 
* add `<f:convertDateTime type="date" pattern="#{msgs['format.date.java']}" />` to its contents
* and `<h:outputText value=" (#{msgs['format.date.label']})" />` right next to it
	
	
Open `Java Resources/src/br.ufes.inf.nemo.autotrab/messages.properties` and add the keys from `crud-msgs.txt`. Like before, find/replace:

* `${Entities}` -> `Semesters`
* `${attribute}` -> `year`
* `${Attribute}` -> `Year`
* `${entities}` -> `semesters`
* `${entity}` -> `semester`

Then replicate the `year` keys to `number`, `startDate` and `endDate`.
	

Open http://localhost:8080/AutoTrab/manageSemesters/list.faces and test it. Create a link to it.

Next steps are a work in progress...

