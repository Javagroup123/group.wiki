# Lambda Expressions in Java

We sometimes get questions about lambdas in Java (available since Java 8). So here are some answers.
This covers some other aspects of functional programming in Java.

## Where can I find a tutorial?

This here is just an FAQ. You also need a book or good tutorial. 
See [further reading] at the bottom.

## What is a lambda expression?

They are used in lambda calculus and often just called "lambda". In Java it is a special notation to implement an interface that has only one single abstract method (more on this later). Such an interface can be defined like a regular interface, but only one method can be abstract.  
So the lambda expression implements only one method and by that also implements the interface itself. The interface has a name and the single abstract method also has a name, but the lambda expressions implementing the type are all anonymous. 

Lambda expressions are supported in Java since Java 8 (released 2014), but an anonymous class can do the same. Lambdas are just shorter and easier to write. Semantically they are very similar. 

### What is the syntax of a lambda?

The lambda itself looks like this:
```java
(<parameters>) -> { <implementation> };
```

And you can use a _method reference_ (see below):
```java
<NameOfType>::<NameOfMethod>
<object>::<NameOfMethod>
<ClassName>::new
```

The tricky part is that you always have to assign it to a variable. Since parameters of methods are variables, you can just pass it directly to a method. The compiler will usually recognize the interface that is needed. It simply looks at the type of that variable and looks for a single abstract method in that type. Then it compiles the lambda expression as a method with the same signature. 

The types of the arguments are usually not required. If there's exactly one argument, you don't need the brackets around it. Zero-arg lambdas need to use `() -> ...`. And if the implementation is just one expression you don't need those brackets and not even the `return` keyword.

Here are some examples:

```java
// explicit types and return statement:
BinaryOperator<String> concat = (String a, String b) -> {
	return a + b;
};
// reverse arguments (higher order), single return expression:
UnaryOperator<BinaryOperator<String>> reverse = f -> (x,y) -> f.apply(y,x);
// single argument and single return exression:
IntFunction<String> i2s = i -> Integer.toString(i); 
// single argument and single statement (void):
Consumer<Object> println = o -> System.out.println(o);
// method reference:
UnaryOperator<String> toLower = String::toLowerCase;

// usage:
println.accept(reverse.apply(concat).apply(i2s.apply(123), toLower.apply("X")));
// output: x123
```

There is no way to shorten the method invocation. This might change in a later version of Java, so you could simply write `println("Hello")`, but in Java 8 you get an Error: `"The method println(String) is undefined"`.

### What is λ?
It's a greek letter and called "lambda". So It's just an other symbol for "lambda". In Java you can actually use it as an identifier if you use UTF:
```java
Function<Foo, Bar> λ = (foo) -> new Bar(foo);
```

### What is a _closure_?
[closures]: #what-is-a-closure
In Java all lambda expressions are closures, because Java allows you to use final (or effectively final) variables that are defined in an enclosing scope:
```java
{ // beginning of a block scope
  final long i = System.nanoTime();
  Runnable r = () -> System.out.println(i);
  r.run(); // prints value of 'i' 
} // end of the block scope
```
Here you get the same value each time you run `r`, because `nanoTime` was only called once and the resulting value was captured once. It's the time before  `r` was created. Compare that to this, where you get the time when `r` is run:
```java
{
  Runnable r = () -> System.out.println(System.nanoTime());
  r.run(); // prints current time
}
```
All this means is that the lambda can **capture and carry state** with them and so at runtime the lambda is a method (or constructor) and values (primitives and references). In the case of a nonstatic method the lambda also captures the object that will be used as "this". The values must be captured from a final variable, but as long as the value isn't changed in the code, it is treated as _effectively final_. Think if a closure as a snapshot of the relevant values and a pointer to the compiled method. The exact implementation depends on the JVM but in any case you get a lambda object, so it can be referenced and passed around. For some reason it doesn't have a name, which would make debugging a lot easier. A closure is listed in a stack trace like any normal method, just with a weird name. A good debugger can show you the captured values and where in the source code it is implemented, so you can step through its lines of code. 

### What is the difference to an anonymous class?
An anonymous class is compiled to a Java class. So it's similar to a named nested class. But a lambda can be compiled to just a method. However, the JVM will treat both like objects and both are always of reference type (not primitive). Think of lambdas as lightweight anonymous classes with only one method.

Anonymous classes can have many methods and they can have a (nonstatic) initialization block. Lambdas implement only one method and you can not really influence how it is initialized (other than using scoped, effectively final values).

Anonymous classes can implement any abstract type (abstract class or interface). A lambda can only implement an interface with exactly one abstract method (i.e. a _functional interface_, see next question).

Both anonymous classes and lambda expressions have no name. This can make it hard to debug your code, since the stack trace will be filled with instances of nameless types. 

## What's a functional interface? 
That's the name they gave the interfaces that have a *single abstract method* and are used as types for lambda expressions and method references. 

The JDK already provides several functional interfaces in the package `java.util.function`. Check them out here:  
https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html

And you can define your own functional interfaces.

### How to define a functional interface?

```java
package com.example.functions;

/**
 * It's just a regular interface. But only one method can be abstract.
 * Other methods must be default or static.
 * This should be annotated as a "functional interface".
 */
@FunctionalInterface
public interface MySingleAbstractMethod {

  /** This is the single abstract method of this interface.  */
  public abstract ReturnType nameOfTheSingleAbstractMethod();

  public default ReturnType someDefaultMethod() {
    // This is not abstract! 
    // See here for more info on default methods: 
    // https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html
  }

  public static ReturnType someStaticMethod() {
    // This is static and therefore not abstract.
  }
}
```

### What does _functional_ mean?
Usually it means that it is a *function*. So functions are functional. But Java doesn't really have functions on a language level. (cf: [Does Java have functions?](https://github.com/Javagroup123/group/wiki/FAQ#does-java-have-functions))  
A function is something that takes some input, returns some output and has no *side effects* (see below). Or more formally:

> A function is a relation that uniquely associates members of one set with members of another set. More formally, a function from *A* to *B* is an object *ƒ* such that every *a* ∈ *A* is uniquely associated with an object *ƒ(a)* ∈ *B*.<small>([Wolfram MathWorld](http://mathworld.wolfram.com/Function.html))</small>

However, a lambda in Java can have side effects, and you can define a void method in a functional interface, because Java isn't really a functional language. It's up to you to make sure your lambdas have no side effects. If you have side effects in some *functional* type you must be very clear about it in your documentation. Some interfaces, such as `Consumer` and `Supplier` would not make any sense without side effects. You should still use the annotation called `@FunctionalInterface` for all interfaces that have a single abstract method. 

### Pure and impure functions.
A function with side effects or varying results (e.g. `System::nanoTime`) can also be called _an impure function_. Those that are _purely functional_ are called _pure functions_. 

### What are _side effects_?
You have a side effect when calling a method alters any state that is visible from outside of that method. So a method is side effect free if only local variables are used and only methods that are also side effect free are called. Most methods in `java.lang.Math`, such as `sin`, are free of side effects. Setters usually have exactly one side effect, because they alter the value of one property of a Java Bean. Constructors usually have no side effects, because they only alter the sate of an object that has not yet been seen by any other method or constructor. Side effects of constructors have always been a bad idea, since in OOP no other code should see a partially constructed object.  
Since methods can have side effects you can only use final (or effectively final) local variables inside a lambda. That way you can be sure that the value is still the same when the lambda gets called.

## What is a higher-order function?
That's any function, which takes another function or returns one, or both. Good examples are `map` and `filter`. See this tutorial:  
https://docs.oracle.com/javase/tutorial/collections/streams/reduction.html

## What is a method reference?

A method reference is a reference to a method or constructor. The name is somewhat misleading, because a constructor is not a method (the JLS says so). But when it comes to lambda expressions, there's no difference. That means you can even assign the constructor of an array (as in `new Foo[5]`) to a variable typed `IntFunction<Foo[]>`:
```java
IntFunction<Foo[]> f = Foo[]::new;
```

But you just use `X::y` instead of `x -> x.y()` or `x -> X.y(x)`. So it's just a shorter notation which can be used instead of a lambda expression.

## Stream API
Since Java 8 we can use streams to work with collections. Sometimes it's easy to just alter some collection directly. But in some situations it's better to use the Stream API to work with the data without altering the underlying collection. 

One difference to iterators is that you can easily process the elements in parallel. Streams use `Spliterator`, which can split the elements into smaller chunks, for more efficient processing. 

Streams allow you to apply functions to elements of a collection. You can use a `Predicate` to filter a stream. You can use a `Function` to *map* the elements to other objects. And once the stream is ready you can apply some `Consumer` to all elements or you *collect* all elements into a new collection.

Oftentimes you pass lambda expressions or method references to a stream. Those should not have any *side effects* (see above) unless it's the `Consumer` that is passed to `forEach`. For a fully functional way you should use `collect`, which will create a new collection, without any side effects.  

The API documentation for Streams can be found here:  
https://docs.oracle.com/javase/8/docs/api/java/util/stream/package-summary.html

## Miscellaneous

### Immutable types.
You should learn how to use immutable types in Java, if you want to use lambdas. See here:
https://docs.oracle.com/javase/tutorial/essential/concurrency/immutable.html

### Idempotence.
An operation is idempotent if for the same input you always get the same output. So it can be applied multiple times without side effects and always producing the same result, i.e. `f(f(x)) == f(x)`

Examples in Java: `String::toLowerCase`, `i -> 1 * 1`, `max(max(x,y), max(x,y))`, [`Closeable::close`](https://docs.oracle.com/javase/8/docs/api/java/io/Closeable.html)

### Tuples
Java does not provide tuples. Just use plain old java objects. Instead you can use some library, such as http://www.javatuples.org/.

### Currying and partial application.

#### Currying
This is rarely used in in Java. See here:
* https://wiki.haskell.org/Currying
* http://learnyouahaskell.com/higher-order-functions

You do not really need currying in Java since you can define any amount of arguments (e.g. BiFunction has two arguments) and all lambdas are [closures]. However, the curried form is the one that allows *partial application* (see below).

`BiFunction` and `BinaryOperator` are not curried. But you can curry them like this:
```java
IntBinaryOperator sum = Integer::sum; // = (a, b) -> a + b;
IntFunction<IntUnaryOperator> c1 = a -> b -> sum.applyAsInt(a, b);
System.out.println(c1.apply(1).applyAsInt(2)); // 3

BinaryOperator<String> concat = String::concat; // = (a, b) -> a + b;
Function<String, UnaryOperator<String>> c2 = a -> b -> concat.apply(a, b);
System.out.println(c2.apply("Hello ").apply("World")); // "Hello World"
````

More generally:
```java
public static <A, B, C> Function<A, Function<B, C>> curry(BiFunction<A, B, C> f) {
  return a -> b -> f.apply(a, b);
}
public static void main(final String[] args) {
  BiFunction<String, String, String> concat = String::concat; // = (a, b) -> a + b;
  Function<String, Function<String, String>> c3 = curry(concat);
  System.out.println(c3.apply("Hello ").apply("World")); // "Hello World"
}
````
You can inline both expressions, so this line runs just fine and does the exact same:
```java
System.out.println(curry(String::concat).apply("Hello ").apply("World"));
```
#### Partial application.
You can take a function with multiple arguments, apply a value to some of them and then return a new function, which takes the remaining arguments. You can do this with curried (see above) function, or function with multiple arguments (i.e. `BiFunction`). Just create a new function that consumes fewer arguments. However, the classic way of doing partial application is passing the first argument to a curried function, which will directly return the remaining function.

#### Example code.
```java
// Addition in curried form:
IntFunction<IntUnaryOperator> f = a -> b -> a+b;
// Apply 1 to get "increment by one":
IntUnaryOperator inc = f.apply(1);
// Using partially applied function:
System.out.println(inc.applyAsInt(41)); // output: 42
```

### Recursion.
Recursion in lambdas is not really supported in Java. It's much easier to use a named recursive method and then use a method reference to it. Just put your recursive code into a static method and then use a reference (i.e. `Type::method`) instead of a locally defined lambda. The reason for this is that a method actually has a name while the lambda is merely assigned to a named variable. You can't reference that variable inside the lambda (at least not in Java 8). So you'd need to use a reference holder (i.e. an array with a single element: `final Function<X,Y> f[] = (Function<X,Y>[]) new Object[1];`) so you can reference that object and read the lambda from it.

In lambda calculus recursion is done just with lambdas, but this is only relevant in theory. Google for *Y Combinator* if you want to know more on this.

### Null and Optional.
You should not use `null` in functional programming. Instead you can use `Optional`. `Null` can not be chained (yet), while `Optional` can. See here:  
* https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html
* http://www.oracle.com/technetwork/articles/java/java8-optional-2175753.html

## Further reading:
[Further reading]:#further-reading

* oracle.com
  * [Official tutorial](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
  * [Quick Start](http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/Lambda-QuickStart/index.html)
  * Getting Started: [Part 1](https://community.oracle.com/docs/DOC-1003597); [Part 2](https://community.oracle.com/docs/DOC-1006954)
* Book: [Java SE 8 for the Really Impatient](http://www.horstmann.com/java8/index.html)
* To learn functional programming you should learn a functional language, such as [Haskell](https://www.haskell.org/) or [Clojure](https://clojure.org/).  
* Lambdas in Haskell: http://learnyouahaskell.com/higher-order-functions#lambdas
* Angelika Langer:  
  * [Tutorial & Reference](http://www.angelikalanger.com/Lambdas/Lambdas.html)
  * [Video Lecture](https://www.infoq.com/presentations/java-8-lambda-streams)
* Lambda Calculus:
  * [A Tutorial Introduction to the Lambda Calculus](http://www.inf.fu-berlin.de/lehre/WS03/alpi/lambda.pdf)
  * Wikipedia: https://en.wikipedia.org/wiki/Lambda_calculus
  * Computerphile: https://www.youtube.com/watch?v=eis11j_iGMs
* Online Tutorials:
  * [Jenkov](http://tutorials.jenkov.com/java/lambda-expressions.html)
  * [Vogella](https://www.vogella.com/tutorials/JavaIntroduction/article.html#lambdas_definition)
  * [Mkyong](https://www.mkyong.com/java8/java-8-lambda-comparator-example/)
* Further questions: 
  * [Does Java have functions?](https://github.com/Javagroup123/group/wiki/FAQ#does-java-have-functions)
  * [Why is a `Consumer<T>` not a `Function<T, Void>`?](https://humanoidreadable.wordpress.com/2014/08/02/consumerfunction/)
