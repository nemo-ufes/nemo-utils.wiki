Welcome to the tutorial "a Java EE Web Profile application with [nemo-utils](https://github.com/nemo-ufes/nemo-utils)". In this tutorial, we start from scratch and give step-by-step instructions on how to use many of the features present in  [nemo-utils](https://github.com/nemo-ufes/nemo-utils).

The running example for this tutorial is _autotrab_, a system which helps professors manage assignments students need to deliver.



## Tool installation and configuration

The following tools and versions were used in this tutorial:

* Java SE Development Kit 7 ([download](http://www.oracle.com/technetwork/java/javase/downloads/java-se-jdk-7-download-432154.html));
* Eclipse IDE for Java EE Developers, codename Kepler (version 4.3) ([download](http://www.eclipse.org/downloads/));
* WildFly 8, certified Java EE 7 ([download](http://wildfly.org/downloads/));
* MySQL Community Server 5.6 ([download](http://dev.mysql.com/downloads/mysql/));
* MySQL Workbench 6 ([download](http://dev.mysql.com/downloads/tools/workbench/));
* MySQL Connector/J JDBC Driver v5.1.30 ([download](http://dev.mysql.com/downloads/connector/j/)).

Installation instructions vary according to operating system (Linux, MacOS or Windows), therefore we have not included detailed, step-by-step instructions on how to install these tools. In general, for Eclipse and WildFly it's enough to unpack them somewhere in your hard drive. We'll refer to the folder where you unpacked these tools as `$ECLIPSE_HOME` and `$WILDFLY_HOME`, respectively. The JDK and the MySQL server and workbench can be installed using an install wizard downloaded from their website or through your system's package manager (e.g.: `apt-get` in Ubuntu Linux or any other [Debian](http://www.debian.org)-based distributions). Finally, the Connector/J driver will be used during WildFly's configuration.


### Set-up Eclipse to work with WildFly

To to deploy our application in WildFly during development more easily, it's recommended to integrate the IDE Eclipse with the application server WildFly. This is done through JBoss Tool, which can be installed through the following steps:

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



### Passo 4 - Criação da base de dados e configuração do servidor de aplicações

Com a base de dados criada, é preciso configurar a fonte de dados no servidor de aplicações para que a unidade de persistência já presente nas configurações do Sigme funcione. Para fazer isso, certifique-se que o servidor JBoss está desligado e siga os passos abaixo:

1. Navegue até o diretório `$JBOSS_HOME/modules` e crie a seguinte estrutura de sub-diretórios: `com/mysql/main` (Utilizamos `/` para separar diretórios, porém usuários de Windows devem substitui-la por `\`);

2. Copie o JAR do MySQL Connector/J para o diretório criado acima. No passo 1, foi feito o download desta ferramenta. Ao descompactá-la, você deve encontrar o arquivo `mysql-connector-java-5.1.23-bin.jar` (o nome pode variar com a versão). Este é o JAR do Connector/J;

3. Ainda na pasta `com/mysql/main`, crie um arquivo com o nome `module.xml` e com o seguinte conteúdo (atenção: se você obteve uma versão diferente do MySQL Connector/J, altere o nome do arquivo `mysql-connector-java-5.1.23-bin.jar` pelo nome apropriado):
	
	```xml
	<?xml version="1.0" encoding="UTF-8"?>
	 
	<module xmlns="urn:jboss:module:1.0" name="com.mysql">
	  <resources>
	    <resource-root path="mysql-connector-java-5.1.23-bin.jar"/>
	  </resources>
	  <dependencies>
	    <module name="javax.api"/>
	  </dependencies>
	</module>
	```
	
4. Navegue até o diretório `$JBOSS_HOME/standalone/configuration` e abra o arquivo `standalone.xml`. Procure a tag `<datasources>` e, dentro dela, adicione a seguinte configuração:
	
	```xml
	<datasource jndi-name="java:/jboss/datasources/Sigme" pool-name="sigmePool" enabled="true" jta="true" use-java-context="true" use-ccm="true">
	  <connection-url>jdbc:mysql://localhost:3306/sigme</connection-url>
	  <driver>mysql</driver>
	  <security>
	    <user-name>sigme</user-name>
	    <password>sigme</password>
	  </security>
	  <statement>
	    <prepared-statement-cache-size>100</prepared-statement-cache-size>
	    <share-prepared-statements/>
	  </statement>
	</datasource>
	```
	
5. Neste mesmo arquivo de configuração, localize a tag `<drivers>` dentro da tag `<datasources>`, e adicione a seguinte configuração:
	
	```xml
	<driver name="mysql" module="com.mysql"/>
	```



### Passo 5 - Implantação do Sigme no servidor e primeira execução

Tudo pronto, o último passo consiste em executar o Sigme pela primeira vez para que as tabelas sejam criadas e os dados iniciais sejam inseridos no banco de dados. Siga os passos abaixo:


1. Dentro do projeto Sigme no Eclipse, abra `Java Resources/src/META-INF/persistence.xml`, selecione a aba _Source_ na parte inferior do editor, localize a propriedade `hibernate.hbm2ddl.auto` que deve estar comentada:

	```xml
	<!--  property name="hibernate.hbm2ddl.auto" value="create" / -->
	```
	
	E "descomente-a":
	
	```xml
	<property name="hibernate.hbm2ddl.auto" value="create" />
	```

2. Na visão _Servers_, clique com o botão direito no servidor JBoss e selecione _Start_ para iniciar o servidor. Assegure-se também que o servidor MySQL está ativo;

3. Clique com o botão direito no projeto Sigme e escolha _Run As > Run On Server_ para implantar a aplicação no servidor. Acompanhe o resultado na visão _Console_. O Eclipse abrirá um navegador interno para acessar a aplicação. Se desejar utilizar um navegador externo, basta apontá-lo para o endereço [[http://localhost:8080/Sigme/]];

4. Neste ponto você pode verificar (usando o MySQL Workbench, por exemplo) se as tabelas foram criadas dentro da base de dados `sigme` no servidor MySQL. Em caso positivo, comente novamente a propriedade `hibernate.hbm2ddl.auto` nas configurações de persistência (em outras palavras, desfaça o que foi feito na instrução 1). Em caso negativo (o que provavelmente será acompanhado de exceções com relação a tabelas não existirem no banco de dados), experimente fazer o undeploy do Sigme, reiniciar o servidor e efetuar um novo deploy. Assegure-se de ter seguido todos os passos anteriores corretamente;

5. Na tela inicial do Sigme, você deve encontrar o link "Instalar Sistema" à esquerda. Clique no link e siga as instruções do próprio Sigme para completar a instalação. Ao final, poderá utilizar o e-mail e senha informados para entrar no sistema, além de verificar que os dados iniciais foram preenchidos no banco de dados (veja, por exemplo, as tabelas City, ContactType, InstitutionType, Regional e State).



Next: [[create and configure the project in Eclipse|Tutorial: a Java EE Web Profile application with nemo utils, part 2]]