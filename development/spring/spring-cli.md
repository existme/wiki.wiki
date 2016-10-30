# Spring Cli

# spring init

The simplest way to generate the most basic spring boot skeleton is
issuing:

~~~bash
 spring init <foldeName>
~~~

And probably then just implementing <ic>ApplicationRunner</ic>
[(ref)](?l=spring-arguments) interface run something.

## List dependencies
If you are curious and want to know more about the dependencies or other
parameter values, you can execute the following command:
~~~bash
$ spring init --list
~~~

To get more help on init, issue:
~~~shell
spring help init
~~~

The simplest form of using init, probably is:
~~~shell
# will create the needed boot pom in com.example package
spring init -d=data-jpa,h2 -x mydir
~~~

## init Samples

To initialize a project use artificate <ic>spring-boot-simple</ic>, issue:

~~~bash
# will create a Maven Java project with groupId=com.existme.test2 , a
# package name=com.existme.test2, using artifactId=spring-boot-simple in
# the current folder (-x)

spring init -g=com.existme.test2 -a=spring-boot-simple --package=com.existme.test2 -name=test2 -x

~~~

To initiliaze the project into the folder <ic>my-dir</ic>, issue:
~~~bash
$ spring init -d=web,jpa my-dir
~~~

Other samples:
~~~bash
# This command will generate a demo.zip file, but with its contents using
# Gradle. It will include the Gradle wrapper so you don’t have to install it.
$ spring init -d=web,data-jpa,security --format=build --build=gradle

# This command will create the build.gradle file with the web, JPA, and
# ecurity dependencies.
$ spring init -d=jdbc,amqp --format=build

# This command will create the pom.xml file. If you don’t add the --build
# parameter, it defaults to Maven. To create a project with the name,
# groupId and artifactId, you need to use the -name , -g , and -a parameters respectively
$ spring init -d=amqp -g=com.apress.spring -a=spring-boot-rabbitmq -name=spring-boot-rabbitmq

# This command will create a spring-boot-rabbitmq.zip file (Maven project)
# with the groupId and artifactId specified. By default, when the package
# name is not specified, it defaults to com.example . If you want to add a
# package convention, you need to add the --package parameter:
$ spring init -d=web,thymeleaf,data-jpa,data-rest,security -g=com.apress.spring -a=spring-boot-journal-oauth --package-name=com.apress.spring -name=spring-boot-journal-oauth

# It’s fine to have a ZIP file for portability, but you can uncompress
# directly into the current directory.
# You simply add the -x parameter:
$ spring init -d=web,thymeleaf,data-jpa,data-rest,security,actuator,h2,mysql -g=com.apress.spring -a=spring-boot-journal-cloud --package-name=com.apress.spring -name=spring-boot-journal-cloud -x
~~~

