# Arguments
Here is a sample:
~~~java
@Component
class MyComponent {
    private static final Logger log = LoggerFactory.getLogger(MyComponent.class);
    @Autowired
    public MyComponent(ApplicationArguments args) {
        boolean enable = args.containsOption("enable");
        if(enable)
            log.info("## > You are enable!");
        List<String> _args = args.getNonOptionArgs();
        log.info("## > extra args ...");
        if(!_args.isEmpty())
            _args.forEach(file -> log.info(file));
    }
}
~~~
To run the application using args either use:
~~~bash
mvn spring-boot:run -Drun.arguments="--enable,arg1,arg2"

# You should see the text: ## > You are enable
~~~
or
~~~bash
mvn package
java -jar target/spring-boot-simple-0.0.1-SNAPSHOT.jar --enable arg1 arg2
~~~

# ApplicationRunner and CommandLineRunner
Spring Boot allows you to execute code before your application starts.
You can implement either of them and you don't need to implement both:

~~~java
@SpringBootApplication
public class SpringBootSimpleApplication implements CommandLineRunner, ApplicationRunner{
    // Application Runner
    @Override
    public void run(ApplicationArguments args) throws Exception {
        log.info("## > ApplicationRunner Implementation...");
        log.info("Accessing the Info bean: " + info);
        args.getNonOptionArgs().forEach(file -> log.info(file));
    }

    // CommandLineRunner
    @Override
    public void run(String... args) throws Exception {
        log.info("## > CommandLineRunner Implementation...");
        log.info("Accessing the Info bean: " + info);
        for(String arg:args)
            log.info(arg);
    }
}
~~~
Another way of implementing it is using <ic>bean</ic>. You can add as
many methods that return a CommandLineRunner as you want. If you want to
execute these in certain order, you can use the <ic>@Order</ic> annotation.

~~~java
@SpringBootApplication
public class SpringBootSimpleApplication {
    Logger log = LoggerFactory.getLogger(Test2Application.class);

    @Bean
    CommandLineRunner myMethod(){
        return args -> {
            log.info("## > CommandLineRunner Implementation...");
            log.info("Accessing the Info bean: " + info);
            for(String arg:args)
                log.info(arg);
        };
    }
}
~~~
