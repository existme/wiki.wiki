# Java Collections
# Initialization

## Initializing Lists and Maps

A nice way of doing this is using [Google Collections](https://github.com/google/guava):

~~~java
ist<String> list = ImmutableList.of("A", "B", "C");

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
