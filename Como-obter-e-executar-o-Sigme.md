O Sigme é uma aplicação [Java EE 6](http://www.oracle.com/technetwork/java/javaee/overview/index.html), [Web Profile](http://www.devmedia.com.br/java-ee-6-web-profile-revista-java-magazine-100/23538) desenvolvida na IDE [Eclipse](http://www.eclipse.org) utilizando o banco de dados [MySQL](http://www.mysql.com). 

Atualmente (fevereiro de 2013) não há disponível nenhuma distribuição binária do Sigme pronta para implantação. Para obter e executar o sistema, portanto, é necessário obter seu código-fonte, compilá-lo e implantá-lo, preparando também a base de dados e a integração entre o servidor de aplicativos e o banco.

A seguir encontram-se instruções detalhadas para obtenção e instalação do Sigme, em 5 passos:

1. Instalação das ferramentas necessárias;
2. Obtenção do código-fonte do Sigme;
3. Integração do servidor de aplicações à IDE e ao projeto;
4. Criação da base de dados e integração ao servidor de aplicações;
5. Implantação do Sigme no servidor e primeira execução.



Instalação das ferramentas necessárias
--------------------------------------

Para executar o Sigme são necessários a IDE Eclipse, o servidor de aplicações JBoss e o banco de dados MySQL. As instruções contidas nesta wiki foram testadas com as seguintes versões destas ferramentas:

* Java SE Development Kit 7 ([download](http://www.oracle.com/technetwork/java/javase/downloads/java-se-jdk-7-download-432154.html));
* Eclipse IDE for Java EE Developers, versão Juno (4.2) SR 1 ([download](http://www.eclipse.org/downloads/));
* JBoss Application Server 7.1.1.Final ([download](http://www.jboss.org/jbossas/downloads));
* MySQL Server 5.6.10 ([download](http://www.mysql.com/downloads/));
* MySQL Connector/J JDBC Driver v5.1.23 ([download](http://www.mysql.com/downloads/connector/j/)).

Versões mais recentes destas ferramentas provavelmente também funcionarão, em especial o servidor MySQL, pois bancos de dados tendem a ser bastante estáveis com relação a atualizações. É provável também que o servidor _JBoss 7.0.2.Final Web Profile Only_ também sirva, caso o leitor prefira fazer o download de um arquivo menor (aproximadamente metade do tamanho do servidor 7.1.1 completo).

Como a instalação varia dependendo do sistema operacional (Linux, MacOS, Windows), esta página não contém instruções detalhadas de instalação. Em geral, para o Eclipse e o JBoss AS basta descompactá-los em algum local do seu disco rígido (utilizaremos os termos `$ECLIPSE_HOME` e `$JBOSS_HOME` para nos referirmos aos diretórios onde foram descompactados, respectivamente, o Eclipse e o JBoss). O kit de desenvolvimento do Java e o MySQL Server podem ser instalados via assistente de instalação (MacOS, Windows) ou por meio de ferramenta de gerenciamento de pacotes (ex.: `apt-get` no Ubuntu Linux e outras distribuições baseadas no [Debian](http://www.debian.org)). O Connector/J será utilizado somente no passo 4 para integrar o servidor de aplicações ao banco de dados.



Obtenção do código-fonte do Sigme
---------------------------------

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

O projeto Sigme aparecerá na visão _Project Explorer_ do Eclipse, possivelmente com uma série de erros. Iremos corrigi-los em seguida.



Integração do servidor de aplicações à IDE e ao projeto
-------------------------------------------------------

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



Criação da base de dados e integração ao servidor de aplicações
---------------------------------------------------------------

Em construção...