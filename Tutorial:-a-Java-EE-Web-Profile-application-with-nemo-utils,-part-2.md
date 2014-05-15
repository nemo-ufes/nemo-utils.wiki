# Project creation and configuration in Eclipse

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