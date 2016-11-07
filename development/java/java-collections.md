# Java Collections
# Initialization

## Initializing Lists and Maps

A nice way of doing this is using [Google Collections](https://github.com/google/guava):

~~~java
List<String> list = ImmutableList.of("A", "B", "C");

Map<Integer, String> map = ImmutableMap.of(
  1, "A",
  2, "B",
  3, "C");
~~~

You should add the following dependecy for that:
~~~xml
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>20.0</version>
</dependency>
~~~

Another way of doing it is using <ic>Arrays.asList</ic>, but the above is
preferred and is more optimized
~~~java
Arrays.asList("one", "two", "three")
~~~

## Using Streams
Another way of initializing lists is using streams:
~~~java
List<String> names = Stream.of("Ken", "Jeff", "Chris", "Ellen").collect(Collectors.toList());
List<Integer> ints = Stream.of(1, 2, 3, 4, 5).collect(Collectors.toList());

String str = "Ken,Jeff,Chris,Ellen";
Stream<String> stream = Stream.of(str.split(",")).collect(Collectors.toList());
~~~

## Using <ic>Arrays</ic>
Arrays also provide a way to create lists:

~~~java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
List<String> names = Arrays.asList("reza","rouzbeh","nima");
~~~
