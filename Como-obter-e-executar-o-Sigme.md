O Sigme é uma aplicação [Java EE 6](http://www.oracle.com/technetwork/java/javaee/overview/index.html), [Web Profile](http://www.devmedia.com.br/java-ee-6-web-profile-revista-java-magazine-100/23538) desenvolvida na IDE [Eclipse](http://www.eclipse.org) utilizando o banco de dados [MySQL](http://www.mysql.com). 

Atualmente (fevereiro de 2013) não há disponível nenhuma distribuição binária do Sigme pronta para implantação. Para obter e executar o sistema, portanto, é necessário obter seu código-fonte, compilá-lo e implantá-lo, preparando também a base de dados e a integração entre o servidor de aplicativos e o banco.

A seguir encontram-se instruções detalhadas para obtenção e instalação do Sigme, em 5 passos:

1. Instalação das ferramentas necessárias;
2. Obtenção do código-fonte do Sigme;
3. Integração do servidor de aplicações à IDE e ao projeto;
4. Criação da base de dados e configuração do servidor de aplicações;
5. Implantação do Sigme no servidor e primeira execução.



Passo 1 - Instalação das ferramentas necessárias
------------------------------------------------

Para executar o Sigme são necessários a IDE Eclipse, o servidor de aplicações JBoss e o banco de dados MySQL. As instruções contidas nesta wiki foram testadas com as seguintes versões destas ferramentas:

* Java SE Development Kit 7 ([download](http://www.oracle.com/technetwork/java/javase/downloads/java-se-jdk-7-download-432154.html));
* Eclipse IDE for Java EE Developers, versão Juno (4.2) SR 1 ([download](http://www.eclipse.org/downloads/));
* JBoss Application Server 7.1.1.Final ([download](http://www.jboss.org/jbossas/downloads));
* MySQL Server 5.6.10 ([download](http://www.mysql.com/downloads/));
* MySQL Connector/J JDBC Driver v5.1.23 ([download](http://www.mysql.com/downloads/connector/j/)).

Versões mais recentes destas ferramentas provavelmente também funcionarão, em especial o servidor MySQL, pois bancos de dados tendem a ser bastante estáveis com relação a atualizações. É provável também que o servidor _JBoss 7.0.2.Final Web Profile Only_ também sirva, porém dois módulos da versão completa do JBoss serão necessários para utilização do Java Messaging Service: `org/jboss/as/messaging`, `org/hornetq/main` e `org/hornetq/ra`. Caso o usuário não esteja familiarizado com o JBoss é melhor utilizar a versão completa listada acima para evitar contratempos.

Como a instalação varia dependendo do sistema operacional (Linux, MacOS, Windows), esta página não contém instruções detalhadas de instalação. Em geral, para o Eclipse e o JBoss AS basta descompactá-los em algum local do seu disco rígido (utilizaremos os termos `$ECLIPSE_HOME` e `$JBOSS_HOME` para nos referirmos aos diretórios onde foram descompactados, respectivamente, o Eclipse e o JBoss). O kit de desenvolvimento do Java e o MySQL Server podem ser instalados via assistente de instalação (MacOS, Windows) ou por meio de ferramenta de gerenciamento de pacotes (ex.: `apt-get` no Ubuntu Linux e outras distribuições baseadas no [Debian](http://www.debian.org)). O Connector/J será utilizado somente no passo 4 para integrar o servidor de aplicações ao banco de dados.



Passo 2 - Obtenção do código-fonte do Sigme
-------------------------------------------

Para obter o código-fonte do Sigme no Github, é preciso instalar a extensão do Eclipse que dá suporte ao Git. Abra o Eclipse (um executável chamado `eclipse` ou `Eclipse` deve encontrar-se no diretório `$ECLIPSE_HOME`) e clique em _Help > Check for Updates_ para instalar as últimas atualizações da IDE. Em seguida, clique em _Help > Install New Software..._ para instalar o EGit:

1. No campo _Work with_, escolha o repositório _Juno_ e aguarde a lista de componentes ser preenchida;
2. Na categoria _Collaboration_, marque o item _Eclipse EGit_;
3. Clique _Next_ e siga o assistente até sua conclusão e a instalação do plug-in, reiniciando a IDE ao final.


Com o EGit instalado clique em _File > Import..._ e escolha a opção _Projects from Git_ dentro da pasta _Git_. Na sequência:

1. Em _Select Repository Source_ escolha a opção _URI_;
2. Em _Source Git Repository_ preencha o campo _URI_ com a URL de acesso do repositório do Sigme no Github, ou seja: `https://github.com/vitorsouza/Sigme.git`;
3. Em _Branch Selection_, selecione apenas o ramo _master_, desmarcando os demais ramos;
4. Em _Local Destination_, os valores default já preenchidos são suficientes;
5. Em _Select a wizard to use for importing projects_, aguarde a clonagem do repositório e, em seguida, escolha a opção _Import existing projects_;
6. Na última tela, _Import Projects_, o Eclipse deve ter reconhecido o projeto Sigme. Basta, portanto, clicar em _Finish_.

O projeto Sigme aparecerá na visão _Project Explorer_ do Eclipse, possivelmente com uma série de erros. Iremos corrigi-los em seguida. Antes, porém, é necessário verificar que o Eclipse está configurado com a codificação de caracteres correta para o desenvolvimento no Sigme. O projeto utiliza a codificação Unicode (UTF-8). Para testar se a codificação está correta, abra o arquivo `Java Resources/src/META-INF/init-data/InstitutionType.data` e verifique se os acentos aparecem corretamente. 

Caso não apareçam, abra as preferências do Eclipse (_Window > Preferences_ ou _Eclipse > Preferences_, dependendo do sistema operacional), escolha a categoria _General > Workspace_, localize a seção _Text file encoding_, selecione a opção _Other_ e o item _UTF-8_ dentro da combo box. Você também pode alterar o encoding padrão nas categorias _CSS Files_, _HTML Files_ e _JSP Files_, todas elas dentro da seção _Web_ e, por fim, também na categoria _XML > XML Files_.

Por fim, arquivos binários não são enviados ao repositório do Github e ainda não tive tempo e paciência para colocar o Maven (ou o Ant) pra funcionar neste projeto. Portanto, é preciso obter a versão citada na [página inicial do Sigme](https://github.com/vitorsouza/Sigme) do [PrimeFaces](http://www.primefaces.org) e do [tema](http://www.primefaces.org/themes.html) utilizado pelo Sigme, colocando os JARs no diretório WebContent/WEB-INF/lib. 



Passo 3 - Integração do servidor de aplicações à IDE e ao projeto
-----------------------------------------------------------------

Sendo o Sigme um projeto em desenvolvimento, a sua implantação no servidor de aplicação se dará por intermédio da IDE. Para tanto, precisamos integrar o servidor de aplicações JBoss e a IDE Eclipse.

O Eclipse não vem de fábrica com suporte às versões mais recentes do JBoss AS. É preciso, portanto, instalar o plug-in [JBoss Tools](http://www.jboss.org/tools): clique em _Help > Install New Software..._; no campo _Work with_ informe a URL do repositório do plug-in (`http://download.jboss.org/jbosstools/updates/stable/juno`); pressione Enter e aguarde a lista de componentes ser preenchida; selecione o item _JBoss Web and Java EE Development_ e prossiga com o assistente até o final, reiniciando a IDE após o término da instalação.

Com o JBoss Tools instalado, é possível integrar o JBoss AS 7 ao Eclipse da seguinte forma:

1. Na perspectiva _Java EE_ (que é aberta por padrão na versão do Eclipse _for Java EE Developers_), localize a visão _Servers_ (geralmente já aberta na parte inferior da tela, do contrário use o menu _Window > Show View_);
2. Dentro desta visão, clique no link _new server wizard_. Caso não o encontre, clique com o botão direito do mouse em algum espaço em branco da visão _Servers_ e escolha _New > Server_;
3. Dentro da categoria _JBoss Community_, escolha a opção _JBoss AS 7.1_ e clique _Next_;
4. No campo _Home Directory_, preencha o caminho completo para o diretório `$JBOSS_HOME`. Em _JRE_, escolha a versão 7 de Java instalada em seu computador;
5. Clique _Finish_ e o JBoss aparecerá na visão _Servers_.

Se tudo correu bem, ao iniciar o servidor (utilizando o botão "play" verde na visão _Servers_ ou clicando com o botão direito sobre o servidor e escolhendo a opção _Start_), eventualmente será exibida na visão _Console_ a mensagem `JBoss AS 7.1.1.Final "Brontes" started` e você poderá ver a página de boas-vindas do JBoss AS 7 acessando a URL http://localhost:8080.

Com o JBoss integrado ao Eclipse, é hora de integrar o Sigme a ele:

1. Clique com o botão direito no projeto Sigme e escolha _Properties_;
2. Na categoria _Targeted Runtimes_, certifique que a opção _JBoss 7.1 Runtime_ seja a escolhida;
3. Na categoria _Server_, marque o servidor _JBoss 7.1 Runtime Server_ como padrão;
4. Clique OK para confirmar as alterações.

Neste ponto, o projeto Sigme não deverá ter mais nenhum erro (confira na visão _Markers_). Porém, não podemos ainda efetuar a implantação, pois precisamos do banco de dados.



Passo 4 - Criação da base de dados e configuração do servidor de aplicações
---------------------------------------------------------------------------

O Sigme utiliza a JPA (Java Persistence API) para a persistência de objetos em banco de dados, apoiando-se sobre o Hibernate provido pelo servidor JBoss como implementação da JPA 2.0. Além da API padrão, o Hibernate oferece uma ferramenta de criação das tabelas do banco de dados a partir das definições das classes persistentes. Portanto, as únicas operações que precisam ser feitas diretamente no banco de dados MySQL são:

* Criar uma base de dados chamada `sigme`;
* Criar um usuário chamado `sigme` com senha `sigme`;
* Dar permissão completa ao usuário `sigme` sobre a base de dados `sigme`.

Tais operações podem ser feitas de qualquer cliente MySQL. No próprio site do MySQL é possível obter o [MySQL Workbench](http://www.mysql.com/products/workbench/), caso você não tenha nenhum cliente instalado ainda. Caso precise de instruções mais detalhadas de como criar uma base de dados e um usuário no banco, dê uma olhada em um [post no meu blog](http://www.inf.ufes.br/~vitorsouza/en/blog/developing-a-java-ee-6-web-profile-application-from-scratch/) (em inglês) no qual explico como desenvolver uma aplicação Java EE 6 Web Profile do zero.

> Nota: [este post em um fórum](http://forums.mysql.com/read.php?160,568387,571696#msg-571696) pode ser útil se você tiver problemas ao tentar adicionar um novo usuário o servidor MySQL usando o MySQL Workbench.

Com a base de dados criada, é preciso configurar a fonte de dados no servidor de aplicações para que a unidade de persistência já presente nas configurações do Sigme funcione. Além disso, o Sigme utiliza o Java Messaging Service (JMS) para envio de mensagens e isso também deve ser configurado. Para fazer isso, certifique-se que o servidor JBoss está desligado e siga os passos abaixo:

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
	
4. Navegue até o diretório `$JBOSS_HOME/standalone/configuration` e renomeie o arquivo `standalone.xml` para `standalone-default.xml`. Em seguida, renomeie o arquivo `standalone-full.xml` para `standalone.xml` para que este seja utilizado por padrão pelo servidor para configurar-se;

5. Abra o arquivo `standalone.xml`, procure a tag `<datasources>` e, dentro dela, adicione a seguinte configuração:
	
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
	
6. Neste mesmo arquivo de configuração, localize a tag `<drivers>` dentro da tag `<datasources>`, e adicione a seguinte configuração:
	
	```xml
	<driver name="mysql" module="com.mysql"/>
	```
	
7. Por fim, utilizaremos as configurações de fábrica do JMS, bastando apenas adicionar uma fila de eventos à configuração. Ainda no mesmo arquivo de configuração, localize a tag `<jms-destinations>` e adicione abaixo da mesma:

	```xml
	<jms-queue name="backgroundEventQueue">
	  <entry name="queue/backgroundEventQueue"/>
	</jms-queue>
	```



Passo 5 - Implantação do Sigme no servidor e primeira execução
--------------------------------------------------------------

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