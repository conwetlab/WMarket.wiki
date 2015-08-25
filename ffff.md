WMarket: Installation and Administration Guide
==============================================

The purpose of this document is to describe how to install and administrate the necessary software on a server so that it can run WMarket.\
WMarket itself is a Java Web Application, packaged in a WAR file and relys on a SQL database.

System Requirements
===================
This section covers the requirements needed to install and use the Marketplace.

Hardware Requirements
---------------------
The following table contains the minimum resource requirements for running the Marketplace:
| Resource     | Requirement                                                                              |
|--------------|------------------------------------------------------------------------------------------|
| CPU          | 1-2 cores with at leas 2.4 GHz                                                           |
| Physical RAM | 2GB-4GB                                                                                  |
| Disk Space   | 10GB The actual disk space will depend on the amount of data being stored within WMarket |

Operating System Support
------------------------
WMarket has been tested against the following Operating Systems:
* Ubuntu 12.04 LTS, 14.04 LTS

**NOTE**: This Installation Guide describes the isntalltion process on a Linux based System.

Software Requirements
---------------------
In order to have the Marketplace running, the following software is needed:

* Database Manager - MySQL (5.5) Server
* Java 1.7.x
* Application Server, Apache Tomcat 7.x
* Marketplace Software

Software Installation
---------------------

### Installing the Marketplace using scripts

**This section only is valid if you are installing the version 3.2.2 or higher**

In order to facilitate Marketplace installation, the script *install.sh* has been provided. This script installs all the needed dependencies, configures the Marketplace instance (database and preferences) and deploys it in the tomcat server. To use this script execute the command:

$ sudo ./install.sh

**Note:** If you use this script you can skip the configuration section; however, it is highly recommended to read it in order to understand the different configuration parameters.

During the execution of the script you will be prompted several times in order to retrieve some information. Concretely:

-   During the installation of MySQL: in Debian/Ubuntu systems the MySQL installer automatically ask a password for the creation of the root user. In CentOS systems the script calls the MySQL configuration command in order to create this password. In a CentOS system you will see something similar to the following:

NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MySQL SERVERS IN PRODUCTION USE! PLEASE READ EACH STEP CAREFULLY! In order to log into MySQL to secure it, we'll need the current password for the root user. If you've just installed MySQL, and you haven't set the root password yet, the password will be blank, so you should just press enter here. Enter current password for root (enter for none): OK, successfully used password, moving on... Setting the root password ensures that nobody can log into the MySQL root user without the proper authorisation. Set root password? [Y/n] Y New password: Re-enter new password: Password updated successfully! Reloading privilege tables.. ... Success! By default, a MySQL installation has an anonymous user, allowing anyone to log into MySQL without having to have a user account created for them. This is intended only for testing, and to make the installation go a bit smoother. You should remove them before moving into a production environment. Remove anonymous users? [Y/n] Y ... Success! Normally, root should only be allowed to connect from 'localhost'. This ensures that someone cannot guess at the root password from the network. Disallow root login remotely? [Y/n] Y ... Success! By default, MySQL comes with a database named 'test' that anyone can access. This is also intended only for testing, and should be removed before moving into a production environment. Remove test database and access to it? [Y/n] Y - Dropping test database... ... Success! - Removing privileges on test database... ... Success! Reloading the privilege tables will ensure that all changes made so far will take effect immediately. Reload privilege tables now? [Y/n] Y Cleaning up... All done! If you've completed all of the above steps, your MySQL installation should now be secure. Thanks for using MySQL!

-   When creating the *marketplace* database: the provided script creates a database for the Marketplace called *marketplace*, to perform this action this script needs MySQL credentials with administrative permission. During this step you will see the following lines:

'marketplace'database is going to be created, Please introduce your mysql user and password with administration permissions (i.e root user). \> User: root \> Password: \>

This script will directly configure some preferences with default values (see the *Configuration* section for more info of the described preferences). Concretely:

-   A database called *marketplace* is created.
-   Database connection is configured with the administrative credentials you provide.
-   A directory for indexes is created and configured in */opt/marketindex/*
-   The Marketplace is deployed in Tomcat as *Marketplace-RI-3.2.1*

### Manually installing the Marketplace

#### Ubuntu/Debian

All the mandatory dependencies can be easily installed on a debian based Linux distribution using *apt-get*:

\# apt-get install mysql-server mysql-client \# apt-get install openjdk-6-jdk \# apt-get install tomcat6 tomcat6-docs tomcat6-admin

#### CentOS/RedHat

In a CentOS/RedHat system, all the required dependencies can be installed using *yum*:

yum -y install mysql-server mysql php-mysql yum -y install java-1.6.0-openjdk-devel yum -y install tomcat6 tomcat6-webapps tomcat6-admin-webapps

Configuration
-------------

This section explains how to create the Marketplace database and how to configure the different preferencies. Note that if you have used the provided script you can just skip this section. However, it is highly recommended to read it in order to understand the different settings.

### Database Configuration

The Marketplace uses an internal database named “marketplace” that need to be created in MySQL. To create it you need to have administrator permissions in MySQL. This usually means that you have to use the MySQL root user with the password you chose during the installation process.

\# Ubuntu/Debian \# service mysql start \# mysqladmin -u root -p[MYSQL\_ROOT\_PWD] create marketplace \# CentOS/RedHat \# service mysqld start \# mysqladmin -u root -p[MYSQL\_ROOT\_PWD] create marketplace

Running the Marketplace requires access to the MySQL tables defined in the Marketplace software package. The DB schema should contain several tables that can be created using the SQL Script from Marketplace software “ddl\_mysql5.sql”

$ mysql -u root -p[MYSQL\_ROOT\_PWD] use marketplace; // ddl\_mysql5.sql statements create table Localuser (LOCALUSER\_ID integer ... ... ... ...

### Application Server Configuration

It is possible to use the Apache Tomcat Application server as is, that is, without any further configuration. However, it is recommended to allow incoming connection to the Marketplace only through HTTPS. This can be achieved by using a front-end HTTPS server that will proxy all requests to Marketplace, or by configuring the Application Server in order to accept only HTTPS/SSL connection, please refer to [this link](http://tomcat.apache.org/tomcat-6.0-doc/ssl-howto.html "http://tomcat.apache.org/tomcat-6.0-doc/ssl-howto.html") for more information.

### Marketplace Configuration

Before you deploy the Marketplace software to your Application Server you have to configure the database.properties file according to your environment.

File Location: marketplace.war/WEB-INF/classes/properties/database.properties

jdbc.driverClassName=com.mysql.jdbc.Driver jdbc.url=jdbc:mysql://localhost:3306/marketplace jdbc.username=[YOUR\_DB\_USER] jdbc.password=[YOUR\_DB\_PASSWORD]

To enable the fulltext search to run properly, you have to specify a folder where the search indexes should be stored.

File Location: marketplace.war/WEB-INF/classes/properties/marketplace.properties

lucene.IndexPath=[PATH\_TO\_INDEXES]

The Marketplace WAR package can now be installed by copying it into “webapp” folder of Apache Tomcat. To install it on other Java Application Servers (e.g. JBoss), please refer to their specific application server guidelines.

Sanity check procedures
=======================

The Sanity Check Procedures are those activities that a System Administrator has to performe to verify that an installation is ready to be tested. Therefore there is a preliminary set of tests to ensure that obvious or basic malfunctioning is fixed before proceeding to unit tests, integration tests and user validation.

End to End testing
------------------

Although one End to End testing must be associated to the Integration Test, we can show here a quick testing to check that everything is up and running. The first test step involves authenticating against the marketplace. The second test step tests if its possible to register a new user.

**Step 1: Authenticate a user**

To quickly check if the application is running open

http://[SERVER\_URL]/FiwareMarketplace/v1/registration/stores/

in your web browser.

Try to login with the demo user account demo1234 (Password: demo1234). If you can authenticate the demo user successfully the Application Server is running and the Marketplace is deployed correctly.

**Step 2: Register a new user**

PUT the following body information:

<?xml version="1.0" encoding="UTF-8" standalone="yes"?\><user username="demoCompany2"\><company\>demoCompany2</company\><email\>demo12132@sap.com</email\><password\>demoCompany2</password\></user\>

to this URL:

[SERVER\_URL]/FiwareMarketplace/v1/registration/userManagement/user using the demo user account demo1234 (Password: demo1234).

Curl Example:

curl -v -H "Content-Type: application/xml" -X PUT --data "@messageBody.xml" -u "demo1234:demo1234" http://[SERVER\_URL]/FiwareMarketplace/v1/registration/userManagement/user

a new user should be created by the system, the http response should have the status 201 and you should be able to login using your new created user.

List of Running Processes
-------------------------

You can execute the following command to check that the Tomcat web server and the MySQL database are running:

ps -ax | grep 'tomcat\\|mysql'

It should show a message text similar to the following:

$ ps -ax | grep 'tomcat\\|mysql' 689 ? S 0:00 /bin/sh /opt/bitnami/mysql/bin/mysqld\_safe --defaults-file=/opt/bitnami/mysql/my.cnf --port=3306 --socket=/opt/bitnami/mysql/tmp/mysql.sock --datadir=/opt/bitnami/mysql/data --log-error=/opt/bitnami/mysql/data/mysqld.log --pid-file=/opt/bitnami/mysql/data/ip-10-234-150-94.pid --lower-case-table-names=1 1055 ? Sl 0:01 /opt/bitnami/mysql/bin/mysqld.bin --defaults-file=/opt/bitnami/mysql/my.cnf --basedir=/opt/bitnami/mysql --datadir=/opt/bitnami/mysql/data --plugin-dir=/opt/bitnami/mysql/lib/plugin --user=mysql --lower-case-table-names=1 --log-error=/opt/bitnami/mysql/data/mysqld.log --pid-file=/opt/bitnami/mysql/data/ip-10-234-150-94.pid --socket=/opt/bitnami/mysql/tmp/mysql.sock --port=3306 1100 ? Sl 0:07 /opt/bitnami/java/bin/java -Djava.util.logging.config.file=/opt/bitnami/apache-tomcat/conf/logging.properties -XX:MaxPermSize=512m -Xms256m -Xmx512m -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager -Djava.endorsed.dirs=/opt/bitnami/apache-tomcat/endorsed -classpath /opt/bitnami/apache-tomcat/bin/bootstrap.jar -Dcatalina.base=/opt/bitnami/apache-tomcat -Dcatalina.home=/opt/bitnami/apache-tomcat -Djava.io.tmpdir=/opt/bitnami/apache-tomcat/temp org.apache.catalina.startup.Bootstrap start 1533 pts/2 S+ 0:00 grep --color=auto tomcat\\|mysql

Network interfaces Up & Open
----------------------------

To check wether the ports in use are listening, execute the command:

$ sudo netstat -ltp

The expected results must be somehow similar to the following:

Active Internet connections (only servers) Proto Recv-Q Send-Q Local Address Foreign Address State PID/Program name tcp 0 0 localhost:mysql \*:\* LISTEN 1055/mysqld.bin tcp6 0 0 [::]:8009 [::]:\* LISTEN 1100/java

Databases
---------

The last step in the sanity check, once that we have identified the processes and ports is to check the database that has to be up and accept queries. For that, we execute the following commands:

$ mysql -u [DB\_USER] -p $ use marketplace; $ show tables;

It should show a message text similar to the following:

+-----------------------+ | Tables\_in\_marketplace | +-----------------------+ | localuser | | rating | | ratingcategory | | ratingcategoryentry | | ratingobject | | ratingsystem | | service | | store | +-----------------------+ 8 rows in set (0.00 sec)

Diagnosis Procedures
====================

The Diagnosis Procedures are the first steps that a System Administrator has to take to locate the source of an error in a GE. Once the nature of the error is identified by these tests, the system admin can resort to more concrete and specific testing to pinpoint the exact point of error and a possible solution. Such specific testing is out of the scope of this section. The following sections have to be filled in with the information or an “N/A” (“Not Applicable”) where needed.

Resource availability
---------------------

The resource load of the Marketplace strongly depends on the number of concurrent requests received as well as on the free main memory and disk space:

-   mimimum available main memory: 256 MB
-   mimimum available hard disk space: 2 GB

Remote Service Access
---------------------

N/A

Resource consumption
--------------------

Resource consumption strongly depends on the load, especially on the number of concurrent requests.

-   the main memory consumption of the Tomcat application server should be between 48MB and 1024MB. These numbers can vary significantly if you use a different application server.

I/O flows
---------

The only expected I/O flow is of type HTTP or HTTPS, on ports defined in Apache Tomcat configuration files, inbound and outbound. Requests interactivity should be low.