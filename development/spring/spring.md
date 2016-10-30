# Spring banner
Create a file named <ic>banner.txt</ic> in <ic>\src\main\resources</ic>
folder. Use [patrokjk/AscII Art Generator](http://patorjk.com/software/taag/)
to create a banner.


# Running Spring boot

To run a Spring Boot application either you can issue:

~~~bash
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

# Using Spring Techonologies in Spring Boot
The key here is to get used to some of the annotations that allow you to
use these technologies very easily. The only thing you need to know now
is that there is an annotation called <ic>@Enable<Technology></ic> for
each of these technologies:

| Annotation              | Description                             |
|-------------------------|-----------------------------------------|
| @EnableJms              | Messaging with JMS technology           |
| @EnableCaching          | Caching abstraction                     |
| @EnableRabbit           | Messaging for the AMQP with RabbitMQ    |
| @EnableBatchProcessing  | Spring batch                            |
| @EnableWebSecurity      | Spring security                         |
| @EnableRedisHttpSession | Spring session                          |
| @EnableJpaRepositories  | Spring data                             |
| @EnableIntegration      | Spring integration                      |