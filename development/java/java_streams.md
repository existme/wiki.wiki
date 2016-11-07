# Streams

- Streams have no storage.
- Streams can represent a sequence of infinite elements.
- The design of streams is based on internal iteration.
- Streams are designed to be processed in parallel with no additional work from the developers.
- Streams are designed to support functional programming.
- Streams support lazy operations.
- Streams can be ordered or unordered.
- Streams cannot be reused.

# Architecture of the Stream API

![Windows Credential Management](img/streams.png)

# Specialized stream interfaces

- IntStream
- LongStream
- DoubleStream

# Creating Streams

## Stream from values
The Stream interface contains two static <ic>of()</ic> methods to create a sequential Stream from a single value
and multiple values:

~~~java
Stream<String> stream = Stream.of("Ken", "Jeff", "Chris", "Ellen");

String[] names = {"Ken", "Jeff", "Chris", "Ellen"};
Stream<String> stream = Stream.of(names);

String str = "Ken,Jeff,Chris,Ellen";
Stream<String> stream = Stream.of(str.split(","))
~~~

The Stream interface also supports creating a stream using the builder pattern using the <ic>Stream.Builder<T></ic>
interface whose instance represents a stream builder. The <ic>builder()</ic> static method of the Stream interface returns a
stream builder.

~~~java
Stream.Builder<String> builder = Stream.builder();

Stream<String> stream = builder.add("Ken")
                               .add("Jeff")
                               .add("Chris")
                               .add("Ellen")
                               .build();
~~~

They produce an IntStream that contains ordered integers between the specified start and end, use:

~~~java
// Create an IntStream containing 1, 2, 3, 4, and 5
IntStream oneToFive = IntStream.range(1, 6);

// Create an IntStream containing 1, 2, 3, 4, and 5
IntStream oneToFive = IntStream.rangeClosed(1, 5);
~~~

## Empty Streams
An empty stream is a stream with no elements. The Stream interface contains an empty() static method to create an
empty sequential stream.

~~~java
// Creates an empty stream of strings
Stream<String> stream = Stream.empty()

// Creates an empty stream of integers
IntStream numbers = IntStream.empty();
~~~

## Streams from Functions


### Stream.iterate

~~~java
// Creates a stream of natural numbers
Stream<Long> naturalNumbers = Stream.iterate(1L, n -> n + 1);

// Creates a stream of odd natural numbers
Stream<Long> oddNaturalNumbers = Stream.iterate(1L, n -> n + 2);

// Creates a stream of the first 10 natural numbers
Stream<Long> tenNaturalNumbers = Stream.iterate(1L, n -> n + 1)
                                        .limit(10);

Stream.iterate(1L, n -> n + 2)
        .limit(5)
        .forEach(System.out::println);
~~~

### Sample function

~~~java
// PrimeUtil is a custom function refer to Begining Java 8 Language features P611
Stream.iterate(2L, PrimeUtil::next)
                .limit(5)
                .forEach(System.out::println);
~~~
