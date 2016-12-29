# Generics
Sample:

```java
public class Wrapper<T> {
    private T val;
    public Wrapper(T val) { this.val=val; }

    public T getVal() { return this.val; }
    public void setVal(T val) { this.val = val; }
}

public class WrapperUtil {
    public static void printDetails(Wrapper<?> gw) {
        // Can assign get() return value to Object
        Object value = gw.getVal();
        String className = null;
        if (value != null) {
            className = value.getClass().getName();
        }
        System.out.println("Class: " + className);
        System.out.println("Value: " + value);
    }

    public static double sum(Wrapper<? extends Number> n1,
                             Wrapper<? extends Number> n2) {
        Number num1 = n1.getVal();
        Number num2 = n2.getVal();
        double sum = num1.doubleValue() + num2.doubleValue();
        return sum;
    }

    public static <T> void copy(Wrapper<T> source, Wrapper<? super T> dest) {
        T value = source.getVal();
        dest.setVal(value);
    }
}

```

## UpperBound Wildcards
In `sum` method, `T` is a type. `<? extends T>` means anything that is of type `T` or its subclass is acceptable. Using your upper bound as `Number`, you can define your method as:


The following snippet will generate compile time error because it's not obvious at compile time what actually `numberWrapper` is. For example,
although it is of type `Integer` but we know that `Double` would cause
problem in this case:

```java
Wrapper<Integer> intWrapper = new Wrapper<Integer>(new Integer(10));
Wrapper<? extends Number> numberWrapper = intWrapper; // Ok
numberWrapper.setVal(new Integer(1220)); // A compile-time error
numberWrapper.setVal(new Double(12.20)); // A compile-time error
```
## Lower-Bounded Wildcards
Specifying a lower-bound wildcard is the opposite of specifying an upper-bound wildcard. The syntax for using a
lower-bound wildcard is `<? super T>`, which means “anything that is a supertype of `T`.”

In method `copy()`, you are saying that the dest argument of the `copy()` method could be either `T`, same as source, or any of its supertype.


```java
@Test
public void testSuperType1() throws Exception {
    Wrapper<Object> objectWrapper=new Wrapper<>(new Object());
    Wrapper<String> stringWrapper=new Wrapper<>("Reza");
    Wrapper<Integer> integerWrapper=new Wrapper<>(12);

    WrapperUtil.copy(stringWrapper,objectWrapper);
    WrapperUtil.copy(integerWrapper,stringWrapper); //Compile time error
}
```

<page number = 113></page>