# Application Configuration

Different ways of configurations:

- <ic>application.properties</ic>: should be located in the root class path
- <ic>application.yml</ic>: should be located in the root class path
- <ic>Environmental variables</ic>: good for cloud scenarios
- <ic>Command line arguments</ic>


**Order of configuration:**

- Command line arguments
- SPRING_APPLICATION_JSON
- JNDI (java:comp/env)
- System.getProperties()
- OS environment variables
- RandomValuePropertySource (random.*)
- Profile-specific ( application-{profile}.jar ) outside of the package JAR
- Profile-specific ( application-{profile}.jar ) inside of the package JAR
- Application properties ( application.properties ) outside of the package JAR
- Application properties ( application.properties ) inside of the package JAR
- @PropertySource
- SpringApplication.setDefaultProperties

# application.properties

~~~yaml
data.server=remoteserver:3030
~~~

##  you can access by <ic>@Value</ic> annotation:
~~~java
@SpringBootApplication
public class Test2Application {
    Logger log = LoggerFactory.getLogger(Test2Application.class);

    @Value("${data.server}")
    String server;

	public static void main(String[] args) {
        SpringApplication.run(Test2Application.class, args);
	}

    @Bean
    CommandLineRunner myMethod(){
        return args -> {
            log.info("## > "+server);
        };
    }


~~~

If you don’t want to use the application.properties , you can inject the
properties via the command line using either of the following methods:

~~~bash
$ java -jar target/myapp.jar --data.server=existme.com:8080
$ mvn spring-boot:run -Drun.arguments="--data.server=existme.com:8080"
$ SPRING_APPLICATION_JSON='{ "data":{"server":"existme.com:3030"}}' mvn spring-boot:run
$ DATA_SERVER=existme.com:3030 mvn spring-boot:run # On windows you should use SET beforehand
~~~

## Custom Properties Prefix

Using <ic>@ConfigurationProperties</ic> you can automatically configure
 a class.

~~~java
@Component
@ConfigurationProperties(prefix = "myapp")
public class MyAppProperties {
    private String name;
    private String surename;

    public void setName(String name) {
        this.name = name;
    }

    public void setSurename(String surename) {
        this.surename = surename;
    }

    @Override
    public String toString() {
        return "MyAppProperties{" +
                "name='" + name + '\'' +
                ", surename='" + surename + '\'' +
                '}';
    }
}
~~~
If you create an <ic>application.yml</ic> in your resources folder like
this:
~~~yaml
myapp:
  name: reza
  surename: shams
~~~
The <ic>MyAppProperties</ic> class will be automatically configured for
you. It's important that you provide setters for the class otherwise,
it cannot set the properties for you. If you want to use other file than
<ic>application.yml</ic>, you can use <ic>@PropertySource</ic> attribute
as follows:
~~~java
@SpringBootApplication
@PropertySource("application-reza.yaml")
public class TestApplication {
    .
    .
    public static void main(String[] args) {
        SpringApplication.run(TestApplication.class, args);
	}
    .
    .
}

~~~


# Relaxed Binding

| Property | Description  |
|----------|---------------|
| message.destinationName  | Standard camel case |
| message.destination-name | Dashed notation (recommended) |
| MESSAGE_DESTINATION_NAME | Uppercase, recommend for OS environment variables |

# Profile Based
Spring allows developers to create custom properties and beans baded on
profiles. You simply have to specify the active profile with the <ic>@ActiveProfiles</ic>
annotation (when you are testing classes) or get the current environment
and use the <ic>setActiveProfiles</ic> method. You can also use <ic>SPRING_PROFILES_ACTIVE</ic>
environment variable or <ic>spring.profile.active</ic> property.

You can use properties file using this format: <ic>application-{profile}.properties</ic>.
An example would be: <ic>application-prod.properties</ic>, <ic>application-dev.properties</ic>

You can run spring boot application with a profile by issuing:
~~~bash
$ mvn clean spring-boot:run -Dspring.profiles.active=prod

# This will result in something like this:
#
#
# INFO 2242 -[m] ...ConfigApplication : The following profiles are active: prod
#
#
~~~

## Activating profile in IntelliJ
You can set the active profile in IntelliJ by going to run/debug configuration:

![IntelliJ Run/Debug Configuration](../../img/ij-profile.png)