## How is a String reference different from a String object?

The object is an instance of the String class (`java.lang.String`). It exists as memory on the Java heap and it behaves like any other object. It is not a *value*. In Java we distinguish between *values* and *objects*. 

Variables only hold values. Since a reference is a value you can assign it to a variable. So when you assign a string to a variable the JVM simply copies the reference, not the String.  

## Why are String objects immutable? 

Strings are immutable in Java, simply because the makes of Java designed them this way ([JLS](http://docs.oracle.com/javase/specs/jls/se7/html/jls-4.html#jls-4.3.3): "A String object has a constant (unchanging) value.").

Making Strings immutable has many advantages over just using an array or <code>char</code>:
* Arrays are not as secure, since any method could alter their contents.
* The performance is better when you do not need to copy the array just so you don't need to worry about other methods altering the string.

Note that these are not reasons why they are immutable. They are problems that are solved by the immutablility of Java Strings. But other languages have other solutions, such as Copy-On-Write-Strings (PHP, Swift, Delphi), which are mutable but still perform well and are just as secure. 

## How are String objects immutable?

Just like any other immutable type. Oracle already has a guide on this:
https://docs.oracle.com/javase/tutorial/essential/concurrency/immutable.html

Note that this doesn't mean you could't use reflection to actually alter the String. 
But this would be prevented by using a Java Security Manager, that would not grant reflection on Strings.

## Why is String final?

That's one requirement to make a class immutable (see above). It prevents you from creating a subclass of String, which could introduce bugs and mutability.

## What are literal constants?

Numbers, booleans and Strings can be defined in the source code as "literals". You literally have the value inside the code. Anything that is a series of decimals is a number. `true` is the literal for one of the two boolean values. And anything inside double Quotes is a String literal.  

## What's the String constant pool?

Strings are used a lot in all applications. And they are special because we can use String literals to create them. Some Strings are used a lot and they would take a lot of space if they existed more than once. So the JVM will put String literals to a constant pool. Note that modern versions of Java will not treat them much different from other objects, but there is a lot of optimization. 

So when you use a String literal in your code it will only exist once, even if you use the same literal in another unit of code. The JVM checks if there is already such a String and will reuse it. 

There are other types of constant memory and you can read about that in the JLS:
* https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-2.html
* https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html#jvms-4.4

## What are the different Constructors used for?

First you need to understand two of the constructors should not be used! 
 
DO NOT USE: str = new String()  
INSTEAD USE: str = ""

DO NOT USE: str2 = new String(str1)  
INSTEAD USE: str2 = str1

For the other constructors you can simply read their API documentation. That's what it's here for.

You will rarely need any of them. Some can be used to get a String of a `char[]` or `int[]` (array of unicode code points).  


## Where do I get the Source Code of the String Class?

It's in the JDK. Install it:  
http://www.oracle.com/technetwork/java/javase/downloads/index.html

Then simply open the source of `java.lang.String`. 

## How can I process a Character Sequence?

You probably want to use `StringBuilder`. It acts as a mutable String alternative and has better performance if you execute many operations on a large String. 

You can also use `string.chars()` to get a stream of code points. This is helpful if you want to peocess one symbol after the other.

You can just use regular Strings, as it already has many methods to help you process Strings. You simply create a new String instance and let the garbage collector take care of unused Strings. The same is true for all immutable types. The important part to understand is that *a variable is not a String*. A String-type variable only holds a reference to a String (or <code>null</code>). Unless the variable is final you can simply assign a reference to another String to it.
 
<pre><code>// One String, two variables:
String greeting = "Hallo";
String backup = greeting;
// We make a new String:
greeting =  greeting.replace('a', 'e');
// We now have our greeting:
System.out.println(greeting);
// But we still have the original:
System.out.println(backup);
backup = null;
// GC can now remove the original String.</code></pre>

## How are Strings implemented in Java?
In Java a `String` represents a sequence of characters in the UTF-16 format (as in many other languages, such as JavaScript, C#, …). A string is an object (instance of `java.lang.String`). The primitive type `char` is used (_code unit_), but some symbols (_code points_) need two chars (_surrogate pair_). The value of a String (which is a `char[]`) can not be altered. But there are mutable types such as `StringBuilder`. 

## What is Unicode?

TODO

## Further Reading

Here are some useful links:

* Strings:
 *   [Tutorial: Data > Strings](http://docs.oracle.com/javase/tutorial/java/data/strings.html)
 *   [API Documentation of `java.lang.String`](docs.oracle.com/javase/8/docs/api/java/lang/String.html)
 *   [Why is String immutable?](https://humanoidreadable.wordpress.com/2014/08/17/why-is-string-immutable/)
* Unicode:
 *   [The Unicode Consortium (official)](http://unicode.org/)
 *   [Unicode Table](http://unicode-table.com/)
 *   [FileFormat > Unicode Character Search](http://www.fileformat.info/info/unicode/char/search.htm)
