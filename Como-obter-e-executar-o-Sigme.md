O Sigme é uma aplicação [Java EE 6](http://www.oracle.com/technetwork/java/javaee/overview/index.html), [Web Profile](http://www.devmedia.com.br/java-ee-6-web-profile-revista-java-magazine-100/23538) desenvolvida na IDE [Eclipse](http://www.eclipse.org) utilizando o banco de dados [MySQL](http://www.mysql.com). 

Atualmente (fevereiro de 2013) não há disponível nenhuma distribuição binária do Sigme pronta para implantação. Para obter e executar o sistema, portanto, é necessário obter seu código-fonte, compilá-lo e implantá-lo, preparando também a base de dados e a integração entre o servidor de aplicativos e o banco.

A seguir encontram-se instruções detalhadas para obtenção e instalação do Sigme, em 5 passos:

1. Instalação das ferramentas necessárias;
2. Obtenção do código-fonte do Sigme;
3. Criação da base de dados;
4. Configuração da conexão ao banco de dados no servidor;
5. Implantação do Sigme no servidor.


Instalação das Ferramentas Necessárias
--------------------------------------

Para executar o Sigme são necessários a IDE Eclipse, o servidor de aplicações JBoss e o banco de dados MySQL. As instruções contidas nesta wiki foram testadas com as seguintes versões destas ferramentas:

* Eclipse Juno (4.2) SR 1 ([download](http://www.eclipse.org/downloads/));
* JBoss Application Server 7.1.1.Final ([download](http://www.jboss.org/jbossas/downloads));
* MySQL Server 5.5.27 ([download](http://www.mysql.com/downloads/)).

Versões mais recentes destas ferramentas provavelmente também funcionarão, em especial o servidor MySQL (cuja versão atual no momento da escrita desta página é a 5.6.10). É muito provável também que o servidor _JBoss 7.0.2.Final Web Profile Only_ também sirva, caso o leitor prefira fazer o download de um arquivo menor (aproximadamente metade do tamanho do servidor 7.1.1 completo).

Como a instalação varia dependendo do sistema operacional (Linux, MacOS, Windows), esta página não contém instruções detalhadas de instalação. Nas seções a seguir, utilizaremos os termos `$ECLIPSE_HOME` e `$JBOSS_HOME` para nos referirmos aos diretórios onde foram instalados, respectivamente, o Eclipse e o JBoss.


Obtenção do código-fonte do Sigme
---------------------------------

Em construção...