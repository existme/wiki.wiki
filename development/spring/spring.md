# Spring init

To initialize a project use artificate <ic>spring-boot-simple</ic>, issue:

~~~bash
# will create a Maven Java project with groupId=com.existme.test2 , a
# package name=com.existme.test2, using artifactId=spring-boot-simple in
# the current folder (-x)

spring init -g=com.existme.test2 -a=spring-boot-simple --package=com.existme.test2 -name=test2 -x

~~~


# Spring banner
Create a file named <ic>banner.txt</ic> in <ic>\src\main\resources</ic>
folder. Use [patrokjk/AscII Art Generator](http://patorjk.com/software/taag/)
to create a banner.


# Running Spring boot

To run a Spring Boot application either you can issue:
~~~java
mvn spring-boot:run -Drun.arguments="--enable"
~~~
Or issue:
~~~java
mvn package
java -jar target/spring-boot-simple-0.0.1-SNAPSHOT.jar
~~~

# SpringApplicationBuilder
~~~java
Logger log = LoggerFactory.getLogger(SpringBootSimpleApplication.class);
new SpringApplicationBuilder(SpringBootSimpleApplication.class).profiles("prod")
    .listeners(new ApplicationListener<ApplicationEvent>() {
        @Override
        public void onApplicationEvent(ApplicationEvent event) {
            log.info("#### > " + event.getClass().getCanonicalName());
        }
    })
    .run(args);
~~~
