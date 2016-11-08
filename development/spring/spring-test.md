# Spring-Boot Test

# The Dependency

~~~xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
~~~

# The test class
It's important to include these two annotations on the test class:
`@RunWith(SpringRunner.class)` and `@SpringBootTest()`.
`@RunWith` runs the test as an spring test and the `@SpringBootTest`
loads the context in test.
~~~java
@RunWith(SpringRunner.class)
@SpringBootTest()
@FixMethodOrder(MethodSorters.NAME_ASCENDING)
public class MyAppPropertiesTest {
    @Autowired
    MyAppProperties prop;

    @Before
    public void setUp() throws Exception {

    }

    @Test
    public void testName() throws Exception {
        System.out.println(prop.getName());
    }
}
~~~

# Available annotations in test classes:

Name                                |  Description
------------------------------------|-------------------------------------
@Test(expected=...)                 |
@Test(timeout=...)                  |
@Timed                              |
@Repeat                             |
@Ignore                             |
@ProfileValueSourceConfiguration    |
@IfProfileValue                     |

# Test Configuration
If you create `src\test\resources\application.yaml` file, tests would
automatically pick that file as the configuration.

Otherwise you can specify specific configuration by using `@ActiveProfiles("name")`
annotation.
# References

- [Spring doc - Integeration testing](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/integration-testing.html)
- [Spring doc - boot feature testing](http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-testing.html)
- [Hamcrest - for flexibility in testing REST APIs](http://hamcrest.org/)
- [JsonPath - for flexibility in testing REST APIs](https://github.com/jayway/JsonPath)
- [Rest Assured -  make testing your REST endpoint even easier](https://github.com/jayway/rest-assured)