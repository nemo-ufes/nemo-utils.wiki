Work in progress...


###### JSF and Facelets

Project properties > Project Facets > uncheck JavaServer Faces > Apply > check it > Further configuration available... > make sure URL Mapping Patterns = *.faces > OK > OK

Copy resources folder to WebContent with default template.

********** Edit the default template, replacing NemoUtils with AutoTrab.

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





###### JPA

Project properties > Project Facets > check JPA > OK

Open [JPA Content] > persistence.xml, add to the <persistence-unit name="AutoTrab">:

		<provider>org.hibernate.ejb.HibernatePersistence</provider>
		<jta-data-source>java:/jboss/datasources/AutoTrab</jta-data-source>
		<class>br.ufes.inf.nemo.util.ejb3.persistence.PersistentObjectSupport</class>
		<properties>
			<!-- Properties for Hibernate -->
			<property name="hibernate.hbm2ddl.auto" value="update" />
			<property name="hibernate.show_sql" value="true" />
			<property name="hibernate.format_sql" value="true" />
		</properties>


Right-click src > New > Class. Package = br.ufes.inf.nemo.autotrab.domain, Name = Semester, Superclass = br.ufes.inf.nemo.util.ejb3.persistence.PersistentObjectSupport (write POS, hit Ctrl+Space and search for it in the list) > Finish

Add @Entity to the class and the following attributes:

	private Integer year;
	
	private Integer number;
	
	@Temporal(TemporalType.DATE)
	private Date startDate;
	
	@Temporal(TemporalType.DATE)
	private Date endDate;

Right-click blank space > Source > Generate getters and setters > Select All > OK.

We have to implement Comparable<Semester> to use it in the Crud:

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

Start the server. Afterwards, check MySQL again. The Semester table should be there.






###### A Crud

First, the static metamodel. Right-click Java Resources > src > br.ufes.inf.nemo.autotrab.domain > New > Class. Name = Semester_, Superclass = br.ufes.inf.nemo.util.ejb3.persistence.PersistentObjectSupport_ (again: write POS, ctrl+space, etc...)

Add @StaticMetamodel(Semester.class) to the class and the following attributes:

	public static volatile SingularAttribute<Semester, Integer> year;
	public static volatile SingularAttribute<Semester, Integer> number;
	public static volatile SingularAttribute<Semester, Date> startDate;
	public static volatile SingularAttribute<Semester, Date> endDate;



Second, the DAO. Right-click Java Resources > src > br.ufes.inf.nemo.autotrab.domain > New > Interface. Change Package to br.ufes.inf.nemo.autotrab.persistence, Name = SemesterDAO. In Extended interfaces, click Add... and add br.ufes.inf.nemo.util.ejb3.persistence.BaseDAO<br.ufes.inf.nemo.autotrab.domain.Semester> (again: ctrl+space is your friend). Mark the interface as a @Local EJB.

Then, Right-click Java Resources > src > br.ufes.inf.nemo.autotrab.persistence > New > Class. Name = SemesterJPADAO, Superclass = br.ufes.inf.nemo.util.ejb3.persistence.BaseJPADAO<br.ufes.inf.nemo.autotrab.domain.Semester>. In Extended interfaces, click Add... and add br.ufes.inf.nemo.autotrab.persistence.SemesterDAO. Mark the class as @Stateless, add the annotated attribute @PersistenceContext private EntityManager entityManager;, have getDomainClass() return Semester.class and getEntityManager() return entityManager. Your basic DAO (no queries) is done.


Third, the service. Right-click Java Resources > src > br.ufes.inf.nemo.autotrab.domain > New > Interface. Change Package to br.ufes.inf.nemo.autotrab.application, Name = ManageSemestersService. In Extended interfaces, click Add... and add br.ufes.inf.nemo.util.ejb3.application.CrudService<br.ufes.inf.nemo.autotrab.domain.Semester>. Mark the interface as a @Local EJB.

Then, Right-click Java Resources > src > br.ufes.inf.nemo.autotrab.application > New > Class. Name = ManageSemestersServiceBean, Superclass = br.ufes.inf.nemo.util.ejb3.application.CrudServiceBean<br.ufes.inf.nemo.autotrab.domain.Semester>. In Extended interfaces, click Add... and add br.ufes.inf.nemo.autotrab.application.ManageSemestersService. Mark the class as @Stateless, add the annotated attribute @EJB private SemesterDAO semesterDAO;, have getDAO() return semesterDAO and createNewEntity() return new Semester().  Your basic service class (no validation) is done.


Fourth, the controller. Right-click Java Resources > src > br.ufes.inf.nemo.autotrab.domain > New > Class. Change Package to br.ufes.inf.nemo.autotrab.controller, Name = ManageSemestersController, Superclass = br.ufes.inf.nemo.util.ejb3.controller.CrudController<br.ufes.inf.nemo.autotrab.domain.Semester>. Annotate the class with @Named @SessionScoped. Add the annotated attribute @EJB private ManageSemestersService manageSemestersService;, have createNewEntity() return new Semester(), getCrudService() return manageSemestersService and initFilters() have the following code:

addFilter(new SimpleFilter("manageSemesters.filter.byYear", "year", getI18nMessage("msgs", "manageSemesters.text.filter.byYear")));

Also, add a controller to the class, with the following code:

	public ManageSemestersController() {
		viewPath = "/manageSemesters/";
		bundleName = "msgs";
	}

Then open Java Resources > src > br.ufes.inf.nemo.autotrab > messages.properties and add:

manageSemesters.text.filter.byYear = by year


Finally, the web pages. Right-click WebContent > New > Folder. Folder name = manageSemesters. Copy list.xhtml and form.xhtml to it. Using Eclipse's Edit > Find/Replace... feature and checking the options Case sensitive and Wrap search, perform the following replacements:

${Entities} -> Semesters
${attribute} -> year

In list.xhtml, locate the <p:column /> tag for the year attribute. Copy and paste it to create columns for number and startDate. For the startDate, use the following:

<h:outputFormat value="#{entity.startDate}">
	<f:convertDateTime type="both" pattern="#{msgs['format.datetime.java']}" />
</h:outputFormat>


In form.xhtml, locate <h:panelGroup id="yearField" /> and replicate it for number, startDate and endDate. If you prefer, copy from the original form.xhtml to Find/Replace ${attribute} with the field name (don't forget ${Entities}!). For startDate and endDate, 
	change p:inputText to p:inputMask, 
	add attribute mask="#{msgs['format.date.primefaces']}", 
	add <f:convertDateTime type="date" pattern="#{msgs['format.date.java']}" /> to its contents
	and <h:outputText value=" (#{msgs['format.date.label']})" /> right next to it
	
	
Open Java Resources > src > br.ufes.inf.nemo.autotrab > messages.properties and add the keys from crud-msgs.txt. Like before, find/replace:

${Entities} -> Semesters
${attribute} -> year
${Attribute} -> Year
${entities} -> semesters
${entity} -> semester

Then replicate the year keys to number, startDate and endDate.
	

Open http://localhost:8080/AutoTrab/manageSemesters/list.faces and test it.
