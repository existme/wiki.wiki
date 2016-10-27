#JPA
## @Component vs @Service vs @Repository vs @Controller

See this StackOverflow [question][q1]


# Hibernate

#Problems:

## No identifier specified for entity

The entity should have a field which is annotated by <ic>@Id</ic>. It's
important to see <ic>@Id</ic> attribute is referenced by <ic>javax.persistence.Id</ic>.
Also it is important that the annotation are placed on <ic>getId()</ic> method
not on the member field itself.

~~~java
import javax.persistence.Id;

@Entity
public class Journal {

    private int id;
    .
    .
    .
    @Id
    @GeneratedValue
    @Column(name = "id")
    public int getId() {
        return id;
    }
~~~

[q1] : http://stackoverflow.com/questions/6827752/whats-the-difference-between-component-repository-service-annotations-in