# Project creation and configuration

Text...




Perspectiva Java EE

File > New... > Other
Maven / Maven Project, Next
"Create a simple project" deve estar desmarcada, Next
Group Id = org.apache.maven.archetypes, Artifact Id = maven-archetype-webapp, Next
Group Id = br.ufes.inf.nemo, Artifact Id = autotrab, Finish

Abra o pom.xml, na aba pom.xml (código-fonte) adicione:

	<repositories>
		<repository>
			<releases>
				<enabled>true</enabled>
				<updatePolicy>always</updatePolicy>
				<checksumPolicy>fail</checksumPolicy>
			</releases>
			<id>br.ufes.inf.nemo</id>
			<name>Nemo/Ufes Maven2 Repository</name>
			<url>http://200.137.66.39/maven2/</url>
			<layout>default</layout>
		</repository>
	</repositories>


Mude para a aba Dependencies, e no campo Dependencies clique Add...
No campo de busca, procure por nemo, os artefatos nemo-utils-* devem aparecer.
Selecione nemo-utils-jee-wp e clique OK.
No Project Explorer, verifique que o JAR do nemo-utils-jee-wp (e suas dependências, e.g., primefaces-4.0.jar) apareceram em Java Resources / Libraries / Maven Dependencies.







O Sigme utiliza a JPA (Java Persistence API) para a persistência de objetos em banco de dados, apoiando-se sobre o Hibernate provido pelo servidor JBoss como implementação da JPA 2.0. Além da API padrão, o Hibernate oferece uma ferramenta de criação das tabelas do banco de dados a partir das definições das classes persistentes. Portanto, as únicas operações que precisam ser feitas diretamente no banco de dados MySQL são:

* Criar uma base de dados chamada `sigme`;
* Criar um usuário chamado `sigme` com senha `sigme`;
* Dar permissão completa ao usuário `sigme` sobre a base de dados `sigme`.

Tais operações podem ser feitas de qualquer cliente MySQL. No próprio site do MySQL é possível obter o [MySQL Workbench](http://www.mysql.com/products/workbench/), caso você não tenha nenhum cliente instalado ainda. Caso precise de instruções mais detalhadas de como criar uma base de dados e um usuário no banco, dê uma olhada em um [post no meu blog](http://www.inf.ufes.br/~vitorsouza/en/blog/developing-a-java-ee-6-web-profile-application-from-scratch/) (em inglês) no qual explico como desenvolver uma aplicação Java EE 6 Web Profile do zero.

> Nota: [este post em um fórum](http://forums.mysql.com/read.php?160,568387,571696#msg-571696) pode ser útil se você tiver problemas ao tentar adicionar um novo usuário o servidor MySQL usando o MySQL Workbench.

