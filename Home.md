# Sound Chat environment

* The Sound Chat is a JEE application running in Glassfish 4.1 with MySQL 5.5 database over an Ubuntu Server 14.04 (trusty)

# Glassfish and MySQL Configuration

* (1) add a MySQL JDBC driver in the `/lib/` your domain, (2) configure in your Glassfish control panel a JDBC Connection Pools to access the database, (3) create in the Glassfish control panel a JDBC Resources with this string `jdbc/__soundchat`

# Compilation, packaging and installation with Maven

* To use the Sound Chat project, it`s necessary that you install Maven on your machine. In Ubuntu, and run the following command:

``sudo apt-get install maven``

* After install Maven, create the `settings.xml` in `.m2 /` directory file in your home or add `${maven.home}/conf/settings.xml` (for more information, please, check, [Maven Web Site](https://maven.apache.org/settings.html)). This file will contain deploy settings, so, modify the below sample `settings.xml` according yout server configuration

```xml
?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" 
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <profiles>
        <profile>
            <id>glassfish-context</id>
            <properties>
                <glassfish.glassfishDirectory>**/opt/glassfish4/glassfish/**</glassfish.glassfishDirectory>
                <glassfish.user>**your admin name**</glassfish.user>
                <glassfish.adminPassword>**your password**</glassfish.adminPassword>
                <glassfish.domain.name>**domain1**</glassfish.domain.name>
                <glassfish.domain.host>**localhost**</glassfish.domain.host>
            </properties>
         </profile>
         <profile>
             <id>replace-context</id>
             <properties>
                 <replace.url>code.inf.poa.ifrs.edu.br</replace.url>
                 <replace.port>8080</replace.port>
             </properties>
         </profile>
    </profiles>
    <activeProfiles>
        <activeProfile>glassfish-context</activeProfile>
        <activeProfile>replace-context</activeProfile>
    </activeProfiles>
</settings>
```
* Download the Sound Chat project:

``git clone https://github.com/rodrigoprestesmachado/soundchat``

* Enter in `pom.xml` directory and run an Maven commad:

``mvn compiler:compile resources:resources war:war glassfish:deploy``

* If you want to reinstall the application, use `glassfish: redeploy`

* If you want, you can create a shell script in your Ubuntu server, for example:

```shell
#!/bin/sh
#
clear
git clone https://github.com/rodrigoprestesmachado/soundchat
cd soundchat
mvn compiler:compile resources:resources replacer:replace war:war glassfish:redeploy
cd ..
rm -Rf soundchat
```