
* ### Tools and Technologies used in this article:
1. Hibernate Core 4.1
1. Maven
1. SQLite 3 database
1. SQLite Manager - Firefox addon
1. JDK 1.6
1. Eclipse 3.7

* ### Create a Java Project using Maven Tool
Using cmd execute the following command to generate Maven compatible Java project named as 'HibernateHelloWorld'.

```
mvn archetype:generate -DgroupId=com.srccodes.example.hibernate 
                       -DartifactId=HibernateHelloWorld 
                       -DarchetypeArtifactId=maven-archetype-quickstart 
                       -DinteractiveMode=false
```

![](http://cdn.srccodes.com/c/072012/7/1.png)

* ### Update pom.xml

Add dependency of Hibernate core and SQLite jdbc library. Also update 'maven-compiler-plugin' so that it uses compilation level 1.5 onwards. Otherwise annotation (introduced in JDK 5) will not work.

_File : pom.xml_

```
<project xmlns="http://maven.apache.org/POM/4.0.0" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>com.srccodes.example.hibernate</groupId>
    <artifactId>HibernateHelloWorld</artifactId>
    <packaging>jar</packaging>
    <version>1.0-SNAPSHOT</version>
    <name>HibernateHelloWorld</name>
    <url>http://maven.apache.org</url>

    <dependencies>
        <!-- hibernate -->
        <dependency>
            <groupId>org.hibernate</groupId>
            <artifactId>hibernate-core</artifactId>
            <version>4.1.4.Final</version>
        </dependency>
 
        <!-- SQLite JDBC library -->
        <dependency>
            <groupId>org.xerial</groupId>
            <artifactId>sqlite-jdbc</artifactId>
            <version>3.7.2</version>
        </dependency>
 
        <!-- junit test -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>3.8.1</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <source>1.5</source>
                    <target>1.5</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

* ### Convert to Eclipse compatible Java project

Open the directory 'HibernateHelloWorld' in command prompt and run the following maven command.

```
mvn eclipse:eclipse
```

On completion of the above command, Maven Java project will be converted to a Eclipse compatible java project.

_Eclipse compatible Java Project structure_

![](http://cdn.srccodes.com/c/072012/7/3.png)

* ### Import project in Eclipse

Open Eclipse IDE and select from the menu File --> Import --> General --> Existing Projects into Workspace

![](http://cdn.srccodes.com/c/072012/7/4.png)

Browse to the directory of the newly converted Eclipse compatible Java Project and click 'Finish' button.

![](http://cdn.srccodes.com/c/072012/7/5.png)

_Screenshot of Eclipse project structure_

![](http://cdn.srccodes.com/c/072012/7/6.png)

* ### Add Hibernate Configuration file

Right click on 'main' and select from context menu 'New' --> 'Folder'.

![](http://cdn.srccodes.com/c/072012/7/61.png)

Enter 'resources' in the 'Folder name' field and click the 'Finish' button.

![](http://cdn.srccodes.com/c/072012/7/62.png)

Copy the 'hibernate.cfg.xml' file in the 'resources' folder.

_File: hibernate.cfg.xml_

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-configuration PUBLIC "-//Hibernate/Hibernate Configuration DTD 3.0//EN" 
"http://hibernate.sourceforge.net/hibernate-configuration-3.0.dtd">
 
<hibernate-configuration>
    <session-factory>
        <property name="show_sql">true</property>
        <property name="format_sql">true</property>
        <property name="dialect">org.hibernate.dialect.SQLiteDialect</property>
        <property name="connection.driver_class">org.sqlite.JDBC</property>
        <property name="connection.url">jdbc:sqlite:mydb.db</property>
        <property name="connection.username"></property>
        <property name="connection.password"></property>
         
        <property name="hibernate.hbm2ddl.auto">update</property>
         
        <mapping class="com.srccodes.example.hibernate.Contact"/>
    </session-factory>
</hibernate-configuration>
```

**Note :**
'mydb.db' is the SQLite database file included with the sourcecode attached in 'Download Source Code' section. You can create db file of your own using 'SQLite Manager - Firefox addon' UI. But copy that file inside 'HibernateHelloWorld' project directory directly.

I have set the property 'hibernate.hbm2ddl.auto' to 'update' so that when you will execute the code it will create the database tables of it's own based on the entity class 'com.srccodes.example.hibernate.Contact') we have written and referenced in this configuration file. 

* ### Configure Java Build Path

Right click on 'HibernateHelloWorld' project and select from context menu 'Properties' --> 'Java Build Path'.
Add 'resources' folder as shown in the screenshot below 

![](http://cdn.srccodes.com/c/072012/7/9.png)

* ### Add SQLiteDialect

Copy from attached source code or download  and add under package 'org.hibernate.dialect' in your project.

**Note :**
dialect is used to help hibernate framework to create underlying database specific SQL query. 


Add SQLiteDialect

Copy from attached source code or download SQLiteDialect and add under package 'org.hibernate.dialect' in your project.
Note :
dialect is used to help hibernate framework to create underlying database specific SQL query. 