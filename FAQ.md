# FAQ: Frequently Asked Questions

## How do I post a question?
**Short answer:**  
All questions must be approved before they are visible. We only accept questions that are written in accordance with the [Rules](./Rules). It might take some time until an admin can approve your post. Facebook will notify you when it is approved.  
Do _not_ select _Create poll_ when you write your question. Do _not_ add any attachments. Just write your *specific* question and click "post".

**Long answer:**  
[How To Post Questions](./How-To-Post-Questions)

## Where are the rules?
List: [Rules](./Rules)  
Tutorial: [How To Post Questions](./How-To-Post-Questions)

## Who are the admins?
We are: https://www.facebook.com/groups/Javagroup123/admins

## Will you do my homework?
No! But we answer your questions, as long as you follow the [rules](./Rules).

## How should I post code?
See here: [How To Paste Source Code](./How-To-Paste-Source-Code)

## My question is not answered here.

It's not the goal of this FAQ to be a complete list with all possible questions and answers.   
Here's what you can do:  
* Read your **text book** (see our [recommended books](./Recommended-Books))
* Try the [**Really Big Index**](https://docs.oracle.com/javase/tutorial/reallybigindex.html)
* **Search** the web (e.g. on Google) for an answer, but stay off crappy online tutorials.
* **Ask** in our group, but abide by the given [**rules**](./Rules).

All of this isn't that hard to do. But learning takes time and effort. 

## Can we create a WhatsApp group?
No! Never use WhatsApp with strangers! Such a group on WhatsApp would be used by criminals to attack other users. They would see your phone number and they can lure you to malicious websites. 

Instead use the facebook app (theres [a group app just for groups](http://www.facebookgroups.com/)) to access [our group](https://www.facebook.com/groups/Javagroup123/) and other groups on facebook. There's also an app for Stack Exchange.

## What will be the output of my code?
Why don't you just compile and run it? If you don't know how, then learn it now. If it's your homework then you should have all information that you need to find it you by reading the code carefully.  
As to _why_ the output is what it is: The computer simply does what you tell it to do. So it's because the specification of the language says it has to be just like that. Or it doesn't, and then it's undefined (_ambiguous_). For Java there's the [JLS](https://docs.oracle.com/javase/specs/), for C++ there's an [ISO standard](https://isocpp.org/std/the-standard), and for JavaScript there's [ECMAScript](http://www.ecmascript.org). 

## How can I&nbsp;...&nbsp;?
There are many ways to solve a problem. Try to solve it on your own. Break down the problem and search the web to find ideas.  
Or show us what ideas you have already, so we can comment on that. State your goal. Ask **specific questions** that can be answered. Or hire someone to do it for you. Our group is for those who want to learn. Don’t expect us to do your work for you. We are here to help learning, not to do your homework.  

## Can I&nbsp;...&nbsp;?
If you already could do it you wouldn't have to ask.   
While some problems are actually unsolvable, there are usually many ways to do something. See above.  

## Does anyone know about _XYZ_?
We are over 100 000 users. The chances are rather high that someone used it before. So just get to the point and ask your actual question. [Learn how to post questions here](./How-To-Post-Questions).

## How does _XYZ_ work? 
Read the manual, documentation, handbook, developer guide. We are not here to read it for you. If there is no documentation then you probably don't want to use it.   

## Which version of Java should I use?  
_TL;DR: Use the latest "long term support" (LTS) release (i.e. Java 11) of any free to use JDK, such as [Adopt-OpenJDK](https://adoptopenjdk.net/)._

This has become a difficult question to answer. You need a Java Development Kit (JDK: contains the runtime, the compiler, and other tools for developers) but you don't know if you should use the one by Oracle, the OpenJDK reference implementation, or some other JDK. And you don't know which version to use.

Side note: Don't pay money for it! The OpenJDK reference implementation should always be _free to use_. So don't get confused when you are on a site by Oracle and they want you to pay for something. You are allowed to use the OpenJDK as it is defined in the license, but you would have to pay for support or for more tools. See the [OpenJDK FAQ](http://openjdk.java.net/faq/) for more information on this topic.

As a beginner who wants to learn Java you should start *without* an IDE. Just use a text editor and the command line interface (bash, powershell etc). Then it doesn't matter much, as long as the Java version isn't older than three years. And the OpenJDK works fine, so you can just use the latest release from [jdk.java.net](https://jdk.java.net/) or from some 3rd party, such as [Adopt](https://adoptopenjdk.net), [Azul](https://www.azul.com/downloads/zulu-community/), [Amazon](https://aws.amazon.com/de/corretto/), [Bellsoft](https://bell-sw.com/pages/downloads/) or [JetBrains](https://confluence.jetbrains.com/display/JBR/JetBrains+Runtime). 

Note that the OpenJDK (you can find downloads on [jdk.java.net/archive](http://jdk.java.net/archive/)) is already compiled, built, and ready to use, but it's not an installer. Instead you just unpack a zip file (or tar.gz file). You have to add the executables (i.e. `java` and `javac`) to your system search path manually (Windows: `%PATH%`; Unix: `$PATH`). This is normal for a developer as this is very basic system administration and to become a programmer you should learn to do this manually on different operating systems to get full control over what that system does. There are many online tutorials on this and java.com has one here: https://java.com/EN/DOWNLOAD/HELP/PATH.XML

When you want to do more than just _hello world_:  
When you think you are ready to use an IDE you should decide on which one to use ([see here](./IDEs-for-Java)) and check which Java version is currently recommended for that IDE. Then use that version of the JDK. You use the JDK both to run the IDE (unless the IDE itself is not based on Java) and to compile and run the code. This is much easier than needing different Java runtimes and JDKs to work on a project as you never use the wrong one.

A more general recommendation is to use the latest **"long term support" (LTS)** release. All features of a LTS release will not suddenly be removed when they make the next LTS version. All other releases (non-LTS) have new features that are only a preview. That means the could be removed later.

Java 8 is supported until 2022 but should only be used for older projects where it wouldn't make much sense to migrate as the new Java features wouldn't give any advantages. But for new projects it makes more sense to use Java 11 or any newer LTS release. Anything older than Java 8 is ancient, unsupported, and shouldn't be used by anyone. If your code will be used by others you should use a release that all users can install and run. So ask them what version they need.

Side note: https://www.java.com/ still gives you Java 8 (last checked on 2020/10/10) even though Java 8 is now almost 6.5 years old and Java 11 would be the latest LTS release. So remember that for some reason even Oracle thinks Java 8 is still the best version for end users.

Links:  
* https://www.oracle.com/java/technologies/java-se-support-roadmap.html
* https://openjdk.java.net/
* http://jdk.java.net/
* https://adoptopenjdk.net/
* https://www.azul.com/downloads/zulu-community/
* https://developers.redhat.com/products/openjdk/download
* https://aws.amazon.com/de/corretto/
* https://bell-sw.com/pages/downloads/
* https://confluence.jetbrains.com/display/JBR/JetBrains+Runtime

## How does _outdated technology_ work? 
We often get questions about outdated technologies. Sometimes because schools still teach about those instead of the new ones. There's no reason to use Swing, now that we have JavaFX. RMI is still used, but you also need to know about web services. And you must know that nobody uses the term _J2EE_ since 2007.  
Don't get held back at learning the more relevant new technologies. Here are the new alternatives to those that are dead, old or just out of fashion:

* Swing → [JavaFX](http://www.oracle.com/technetwork/java/javase/overview/javafx-overview-2158620.html)
* Applets → [HTML5](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5) and [JavaScript](./Java-≠-JavaScript)
* JSP → [JSF](http://www.oracle.com/technetwork/java/javaee/javaserverfaces-139869.html)
* RMI → [Web Services](https://docs.oracle.com/javaee/7/tutorial/partwebsvcs.htm#BNAYK) (SOAP or REST) / Actors ([Akka](http://akka.io))
* J2EE → [Java EE](http://www.oracle.com/technetwork/java/javaee/overview/index.html)
* [java.util.Vector](https://docs.oracle.com/javase/8/docs/api/java/util/Vector.html) → [java.util.ArrayList](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html)

## How do I use the Java class/interface _XYZ_?
Install the [Java SE Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html), which comes with source code, and open the unit of that type. You can see all the code and even step through it with a debugger.  
Or just read the online Java API reference: https://docs.oracle.com/javase/8/docs/api/index.html  

## What are the differences between _X_ and _Y_?

These questions are impossible to answer. What would you expect for this question:  
_What is the difference between blue and red?_  
Both are colours and they are not the same. If you ask for the differences of Java and C# you get a similar answer, but it wouldn't really help you: Both are programming languages, but they are not the same. An actual list of all differences would be interminably long. We could try to give you a short list of some key differences, but for that we'd need to know why you are interested in them. "One is by Oracle and one by Microsoft" might be completely irrelevant for you.  
Just learn both and see for yourself. 

## What should my Java code look like?

You can read the Java Code Conventions:  
http://www.oracle.com/technetwork/java/codeconventions-150003.pdf

It's an old document, but it will give you an idea on what Java code should look like.

And we have out own example code here:  
https://github.com/Javagroup123/group/blob/master/code/style/NameOfType.java

## How can I deploy my application?

Oracle explains deployment here:
http://docs.oracle.com/javase/tutorial/deployment/

This still mentions [*applets*, which are dead](#how-does-outdated-technology-work). So skip that!  
*Webstart* only makes sense if you want to share it online with many people.  
What you probably need is "**Deploying Self-Contained Applications**", so read that.  
And maybe ["Jar to Exe"](./Jar-to-Exe) helps you understand deployment a bit better. To distribute it you simply publish it on a web server (which should support HTTPS) so users can download the file.
 
## How can I convert a Jar to Exe?
See here: [Jar to Exe](./Jar-to-Exe)

## Is Java the same as JavaScript?
No! See: [Java ≠ JavaScript](./Java-≠-JavaScript)

## What books/websites can you recommend?
See here: [Recommended Books](./Recommended-Books)

## Which is the best IDE?
See here: [IDEs for Java](./IDEs-for-Java)

## How can I debug my code?
Check the output in the command line interface. You might get compiler errors if the code can't be compiled. Or runtime exceptions if something goes wrong when the program is running. [You can try to print a stack trace](./Stack-Trace).  
Your text book should explain in more detail how you can track down bugs and how to handle exceptions. Or just check out the official tutorial: https://docs.oracle.com/javase/tutorial/essential/exceptions/

## How long does it take to learn Java?
The basics take a year or so. Then you should have a good understanding of OOP to solve simple programming tasks. It takes much more time to learn everything about Java. [Some say it takes 10 years](http://norvig.com/21-days.html). And you will need more experience and knowledge to be a good programmer. So read the next two questions and answers too!

## What do I need to learn to become a programmer?
You obviously need to learn basic programming and you learn that using one language at first. That language can be Java. This takes some time ([see above](#how-long-does-it-take-to-learn-java)).
You also need to know about [requirements] engineering, hardware, [databases](./Databases), networks, user interface, design patterns, software construction, unit testing and test-driven development, security, compilers, mathematics, operating systems, agile software development, continuous integration, protocols, etc cetera, et cetera...  

And you will want to know more than just one language. Object oriented programming (Java, C#) is very popular, but you should also have some knowledge about procedural programming (C, Pascal), functional programming (Scala, Haskell), dynamically typed languages (Groovy, JavaScript), shell scripting (Bash, PowerShell). And you should know many frameworks and tools. Only then you are able to choose the right technology for your projects.

More on this: The next question and [this article](https://dzone.com/articles/the-technical-skills-you-need-to-have-as-a-softwar).

## Which is better: *X* or *Y*?

We often get this question. Sometimes about languages (e.g. Java vs Python) and sometimes about different [IDEs](IDEs-for-Java) (e.g. Eclipse vs IntelliJ) or other software. 

Ask yourself these questions instead: 
* Which is better: Spanish or Chinese? 
* Which is better: A hammer or a screw driver? 

Chinese isn't always better just because there are more Chinese speakers worldwide than Spanish, English and Arabic speakers together. In the field of computer science you are probably better off learning English.  
A screw driver is not the right tool to put in nails. No matter how much you think your screw driver is a [*golden hammer*](https://en.wikipedia.org/wiki/Law_of_the_instrument).  
Once you understand this, you should see how useless the question is. It won't actually get you anywhere. 

To be a good programmer you must learn many languages and tools. Learn Java, Python, Haskell, C++, Swift, etc. You don't need to learn every language. It's probably safe to say that you don't need COBOL. But even this could be useful to learn more about the history of programming languages and have a better understanding of programming languages in general. 

Some things to remember:
* Languages have **no speed**. So Java is not *faster* or *slower* than any other language. Just like Russian isn't faster than German. Or ask yourself how many meters per second faster Java could be.
* Nearly all programming languages are **Turing-complete**. So your favourite language isn't more powerful than any other language. 
* **Metrics**, such as *lines of code*, are always linked to other properties, such as *readability*. Too many lines for a simple task is bad when there's much *boilerplate code*. But short code that is hard to read is also not optimal. In theory you could design a language that only needs a single keyword to program a banking system. But then you'd just have a language with a keyword for every conceivable software. That's not what we need. Java has about 50 keywords. Some have more, some have fewer. 
* A language should not be easy for beginners. Brainfuck is a language with only eight simple commands. It could not be any simpler. Just learn those eight commands and you know everything there is to know about that language. But it's not useful, which becomes clear when you look at Brainfuck code. A good language tries to be efficient for professionals. Try to become one.
* There are always **flaws in every language** and APIs. As soon as the specifications are finished everyone is a little wiser and there are things that could have been designed better. The name `NullPointerException` is quite silly for a language without pointers. But you can find such gaffes in every language (except some simplistic esoteric languages). 
* Those who claim that some language is better than others usually just lack experience and don't know the fields in which the other languages would be better suited. Someone who has never seen a screw would not understand the purpose of a screw driver. They simply need to broaden their horizons.

Read the next answer as well.

## Which is the most important language to learn?
It's English. Most technical literature, documentation etc. is in English. Even the programming languages use English keywords. So the one language you must learn is English. When it comes to programming languages it is important to know paradigms and concepts. Learn object oriented and functional programming, imperative and declarative programming, parallel computing, metaprogramming, and so on. Learn many programming languages. Java is a good start, but just one probably won't be enough.

Read the previous answer as well (unless you already read it, we don't want you stuck in an infinite loop).

## What topic should I pick for my final project?
We can't pick a topic for you. But here is a quick guide, so you can pick your own topic:

1. Check very carefully what your college/university is asking for. What will you get marks for? What must you hand in, in what format?
2. Talk to your teacher for ideas.
3. Ask the college to give you sample projects from previous years - good and bad.
4. Google final year project ideas.
5. What are you interested in? Economics? Finance? Commerce? Physics? Electronics? Video games? Computer science? Robots? Knitting? Do a project about what you are interested in (and know something about).

## Where can I find source code?

Just install the JDK and look at the code of the JRE. But note that this code is highly optimized. Usually there is less focus on performance and more on readability. 

At first you should look at *library* code. This code can just be used in any project and is easy to understand, while *frameworks* provide interfaces and annotations and are hard understand for beginners. 

There are many sites with open source projects:
* https://github.com/
* https://sourceforge.net/
* https://about.gitlab.com/
* http://savannah.gnu.org/

## Real world vs. real time

### What is *real time*?

First off: it's not the same as *real world* (see below).  
In programming the term is used to describe anything that needs to be done without noticeable delay, before the result would become out-of-date. *Real time computing* describes systems that need to do something in *real time*. In Java that means the JVM must not do any garbage collection while some important event needs to be handled. This can be done by configuration of the JVM (JVM tweaking) and using some special GC implementation for that task. But this also has an impact on hardware [requirements] and how the system is programmed.  

As a beginner you might do a project where real time is relevant. For example video processing, where the video needs to be shown without any noticeable delay. Augmented reality is a popular thing for mobile apps, which alters the video in real time. (This was a *real world* example of *real time*.)

Unless you actually need something done in real time, it's something else you're thinking of. So don't use that term.

*Real-time* (with a hyphen) is the same as *real time*.

### What is *real world*?

First off: it's not the same as *real time* (see above).  
The *real world* is everything that isn't just hypothetical or virtual. Anything that exists in reality.
For example there are *real world examples* and *real world applications*. In tutorials you will find many examples that are not real world. "Hello World" is not used in the real world. However, you could find real world examples of bugs, such as *possible null pointer dereference* and *buffer overflows*. You can find them using an analysis tool (such as *SpotBugs*), which would be a real world application of such a tool. But a tool to check if a program will always halt is only theoretical - [it doesn't exist in the real world](https://en.wikipedia.org/wiki/Halting_problem). 

*Real-world* (with a hyphen) is the same as *real world*.

## What are objects, classes, abstract classes, and interfaces?

Your text book explains them all. And there is a great tutorial by Oracle on [Object-Oriented Programming Concepts](https://docs.oracle.com/javase/tutorial/java/concepts/). But it is difficult for beginners to understand the different types of types in OOP/Java. The keyword `abstract` is confusing because to describe an _abstract idea_ you use an interface (such as `Set`, `List` or `Map`). For a partial implementation of basic state and behaviour you use an _abstract class_ (such as `AbstractSet`, `AbstractList` or `AbstractMap`). Then, to fully implement the idea, you use a _class_ (such as `HashSet`, `LinkedList` or `EnumMap`).

See the next question.

## Should I use abstract classes or interfaces?

In most cases it's best to start with an interface. You always should have an interface, because that allows you to have different implementations (including dynamically created mocks for testing). Abstract classes are good for everything that is usually the same in many implementations. Or as a base implementation for most implementations that don't rely too much on optimisation. `AbstractList` is a good example of this. For a highly optimised `List` you would not use it. But to just quickly implement the `List` interface you can use it.

The next question is also about the design of interfaces and abstract classes.

## Should methods be final?

Overrides often cause the [fragile base class problem](https://en.wikipedia.org/wiki/Fragile_base_class). Making methods final whenever possible is a great way to get a stable design because nobody can override that method and introduce problems. Classes that contain non-final methods are often fragile, which is to be prevented. But not all methods can be final. That's why it's important to document non-final methods in detail so that programmers know how to override them correctly.

All methods should be one of these:

* `abstract`: There's no implementation block, must be implemented in some extending class.
* `final`: Implementation is given and can't be overridden.
* _empty_ or _trivial_ (`default` if it's in an interface): Implementation is empty or based on simple calls to abstract methods (no complex logic). The method is documented with precise rules for overriding.

Example code with fragile base class problem:
* [Interface](https://github.com/Javagroup123/group/blob/master/code/FBCP/SomeInterface.java)
* [Abstract Class](https://github.com/Javagroup123/group/blob/master/code/FBCP/AbstractClass.java)
* [Implementation](https://github.com/Javagroup123/group/blob/master/code/FBCP/PredicateImplementation.java)

## Does Java have functions?

No and yes. On a language level it only has *methods* and *constructors*. So methods (such as setters and getters) should always be called methods, not functions. 

However, if you define a type called `Function` then any instance of it is a *function*. And since Java 8 we even have a predefined interface called `java.util.function.Function<T, R>`, which models a function. 

See also: [Lambda Expressions](./Lambda-Expressions)

The term comes from mathematics and is defined as follows:

> A function is a relation that uniquely associates members of one set with members of another set. More formally, a function from *A* to *B* is an object *ƒ* such that every *a* ∈ *A* is uniquely associated with an object *ƒ(a) ∈ B*. 
(http://mathworld.wolfram.com/Function.html)

Compare this to the definition of a method:
> A method declares executable code that can be invoked, passing a fixed number of values as arguments.  
> ([JLS: Method Declarations](https://docs.oracle.com/javase/specs/jls/se10/html/jls-8.html#jls-8.4))

A static method can also be a function if it is static, has a parameter, is not void, and has no side effects. All methods in `java.lang.Math`, except for `random()`, are functions. 

And you can use a method reference on a function, which allows you to use higher-order functions. There are more interfaces to model special functions. A `BiFunction` takes two arguments. A `UnaryOperator` is a `Function` that produces a result of the same type as its operand.

Here's an example:

```java
	public static void main(String[] args) {
		UnaryOperator<Double> f = Math::sqrt;
		UnaryOperator<Double> f2 = twice(f);
		System.out.println(f2.apply(4096d));
	}
	/** Creates a new function which applies <i>f</i> twice to its operand. */
	static <A> UnaryOperator<A> twice(UnaryOperator<A> f) {
		return (x) -> f.apply(f.apply(x));
	}
```

## Should I use finalize?

No. The method `Object.finalize()` should be avoided. Since Java 9 (released in 2017) it is deprecated. Some authors and teachers might tell you to implement `finalize`, but that just means that they lack experience and therefore are not aware of the problems. For more information read *item 7* in Effective Java by Joshua Bloch for more information:
https://www.informit.com/articles/article.aspx?p=1216151&seqNum=7

In most cases you should instead use `try-with-resource`. For that you implement `AutoCloseable` and then use it like this:  

```java
try(Foo foo = new Foo()) {
  // Use your instance of Foo.
} // Resource gets closed here.
```

You rarely need to have any code run when an object is garbage collected. It could be done using a [PhantomReference](http://docs.oracle.com/javase/8/docs/api/java/lang/ref/PhantomReference.html), and since 
Java 9 there is an official API called [`java.lang.ref.Cleaner`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/lang/ref/Cleaner.html) (previously `sun.misc.Cleaner`). You can then implement an interface called `Cleanable`, which makes it easy to clean up after some object. But you simply won't need it.

## Should I use java.io.Serializable?

No. Just like finalize (see above) this is something the language offers but that does not mean you should use it. Some frameworks might allow you to make your beans serializeable, but then the framework has full control over the data and can make sure it can't be manipulated. And that's the problem: An attacker can send malicious data to your server, where it is deserialized. This can be used to attack your system. There is a [chapter](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/ch12.xhtml) on this in "Effective Java", which explains how you can prevent certain attacks. The first item is "Prefer alternatives to Java serialization".

There is not much to think about when it comes to avoiding something with a massive security issue. And it makes little sense to use it where it might not matter now, like storing session data locally, as later on you might need to change the behaviour due to new requirements. Wouldn't you want to use something that is not inherently unsafe?

What you can use instead is **JAX-B**:  
https://docs.oracle.com/javase/tutorial/jaxb/intro/index.html  
It allows you to read and write your objects as XML and JSON (both text based). The security risks are much lower, so you can even use this to read data coming from a client. And you can use both XML and JSON with any programming language. Serializable, on the other hand, only works with Java and only with the exact same code base.

## IEEE 754  
We often get questions such as:  
### Why is 0.2 + 0.1 not 0.3?  
A computer stores all data as a series of bits (0 or 1). So even if you let the computer use up all your memory there will always be a certain imprecision on fractions. Primitive data types (`boolean`, `int`, `double`) have a certain size. The JVM uses 4 bytes for `float` and 8 bytes for `double` values. So there is only a certain finite set of values available. 

Since this is binary (base 2) you get infinite positions after the decimal point for values such as:
```
 1/(2*5) = 0.1₁₀ = 0.0001 (1001)⋯₂
```

Just as `1/3` is `0.(3)⋯` in decimal. `0.2` is `1/5`, but five is a primary number. Five can not be represented as a multiple of twos. The value `0.1` is just half of that, so the same applies. The number used by the computer is a tiny bit above the actual value you might expect. So the sum of both are two tiny bits greater than `0.2+0.1` and this is then represented as 0.30000000000000004 as seen here:

`System.out.println(.2 + .1); // 0.30000000000000004`

Java uses IEEE 754 as the standard for representation and calculation of floating point numbers. It is used in Java and many other languages and platforms, such as ECMAScript (JavaScript) and C#/.NET.  

What's confusing about `.2 + .1 = 0.30000000000000004` is that there actually is a value that is closer to `0.3`, but both addends are a bit larger. This imprecision gets added and therefore increased.  
This example shows that `0.3` can be the result of some calculation:  
`System.out.println(3d/10d); // 0.3`

And this explains why you should never use `==`, `>`, `<=`, etc. for comparison of floating point numbers:  
`System.out.println(3d/10d == .2+.1); // false`

### Why is (1234567890F == 1234567936F)?

(Note: The suffixes `L`, `F` and `D` are used in Java to tell the compiler that the number is a `long`, `float`, `double`, respectively.)

The problem with imprecision gets worse when the numbers are far away from zero (positive or negative). This code prints `1234567936.000000`:

```java
  float f = 1234567890F;
  System.out.printf("%f", f);
```

Float (single-precision) only has a [_Mantissa_](https://en.wikipedia.org/wiki/Significand) of 23 bits stored resulting in 24 bits of precision. That's why `2^24` is the largest `float` number that still matches the `int` value.
After that you get imprecision larger than 1. And that's why you get `true` for `1234567890F == 1234567936F`.  
Double has 52 bits for the Mantissa, which gives 53 bits of precision. The largest integer is `2^53`, which is equal to `9007199254740992L`. Adding one (i.e. `d++`) does nothing while adding a bit more than one gives you 9007199254740994. You can also use `Math.nextAfter(start, direction)` to increment to the next possible value.

Try this code to see how it behaves around the largest long integer representable by double:
```java
public static void main(String[] args)  {
  long two53 = java.math.BigDecimal.valueOf(2).pow(53).longValue();
  for (long i = two53 - 5; i < two53 + 5; i++) {
    double  f = i;
    if(two53 == i) System.out.print("2^53: ");
    System.out.printf("%d = %.0f; %s %s %n", i, f, ((double) i) == f, ((long) f) == i);
  }
}
```

### Floating point numbers as ranges.

Think of a floating point number as a range on the number line of real numbers or a small subset of ℝ. A set is a collection of elements. A range of numbers is a kind of set, as it is a subset of continuous elements of some other ordered set, defined by a start and an end. In programming we usually include the start and exclude the end:   
_range from 1.0 to 2.0_ = `[ 1.0, 2.0 [` = `(x | x ≥ 1.0 ∧ x < 2.0 )`

Integers are sometimes the result of rounding. We say 55 mm, when it's actually 55.10942846 mm simply because it's precise enough. So 55 mm could be anything from 54.5 mm to 55.5 mm. Everyone working with the values has to be aware of the imprecision. 

IEEE is similar to that, but the _length_ of the range (i.e. distance between start and end, as the cardinality is always infinite) depends on how close it is to 0. You can easily write the code to see that 1000F includes 1000.00001F, but 1F does not include 1.00001F. 

That’s not such a strange concept. You should already be familiar with this:   
Distance Earth to Sun: ~ 149.6E9 metres  
Radius of Cobalt atom: ~ 1.52E−10 metres  

Now add one metre to these values. An astrophysicist wouldn't mind so much as the distance changes slightly anyway and on metre isn't relevant. But a chemist would have to think you are crazy as no atom is this large. It depends on the order of magnitude. IEEE 754 incorporates this. 

See `Math.ulp` for the unit in the last place. It lets you see how imprecise a value might be. The ulp for one million is 0.0625. There are other interesting methods, such as `nextAfter`.

Each floating point value has one **string representation** that represents the range. It's always the shortest, but at least has ".0" just to show that it's not an integer. Only the negative sign is used. I.e. negative zero is "-0.0", but positive zero is just "0.0". Larger numbers get represented using "E" (aEb = a×10ᵇ). `9007199254740992D` is "9.007199254740992E15", but it also includes `9007199254740993D`. These string representations can also be used in Java code and it makes sense to use that same representation for consistency.

### Infinity and NaN

IEEE 754 also knows _infinity_. So it actually defines that `x/0 = ±∞` with x ≠ 0, ± is the same sign as x has and it does not throw an `ArithmeticException`. Then there is a value for _not a number_. You get `NaN` if the result is in any way _not a number_ (i.e. _undefined_ or _not computable_):

```
System.out.println(Math.asin(2)); // NaN   
System.out.println(.0/.0); // NaN
System.out.println(Math.sqrt(-1)); // NaN
```
NaN is special because it is not equal to itself. 

### Miscellaneous

Pi (π) is not rational, so Math.PI is only an approximation.  
You can use the keyword `strictfp`. See: https://en.wikipedia.org/wiki/Strictfp   
-0 and +0 are two values, but they are equal.   
When boxed, some rules do not apply, because they are objects. So `NaN` as an object is equal to another object representing `NaN`. Both negative and positive boxed zero are distinct objects.   
All this is rather confusing for beginners, but is something a programmer must be aware of. Imprecision isn't that hard to grasp. But there are some things about IEEE 754 that are very confusing. Make sure you understand it well.

### How can I get arbitrary-precision decimal numbers?
Just use [`java.math.BigDecimal`](https://docs.oracle.com/javase/9/docs/api/java/math/BigDecimal.html). It will use a larger array if needed. But it still can't represent infinitely long numbers.  
Example:
```
BigDecimal a = new BigDecimal("0.1");
BigDecimal b = new BigDecimal("0.2");
System.out.println(a.add(b)); // 0.3
```
More on this:  
* https://blogs.oracle.com/corejavatechtips/the-need-for-bigdecimal
* https://docs.oracle.com/javase/9/docs/api/java/math/BigDecimal.html

### What about currency?
You can use the Money and Currency API (JSR 354, since Java 9) or just use an integer (or long) for the smallest fractions. For Euros, Dollars and such currencies you simply store cents and in representation you add the decimal point. 100 €-cents is shown as `€ 1.00` and you don't even need to use fractions for data storage or calculations. If you need more precision (i.e. for stock and forex trading) you should use some library that is specially made for these kind of calculations.

### Further reading on floating point numbers
http://steve.hollasch.net/cgindex/coding/ieeefloat.html    
http://www.dummies.com/programming/java/floating-point-data-types-in-java/  
https://en.wikipedia.org/wiki/IEEE_floating_point  
http://introcs.cs.princeton.edu/java/91float/  

## What are requirements?
[requirements]: #what-are-requirements
People often confuse requirements with features or technical details or architectural design decisions.
A requirement is a documented need. It's something that your finished system is *required* to do. 
Requirements come from *stakeholders* (in school projects your teacher is the stakeholder). Stakeholders usually don't know what requirements are, that's why you need to ask "[why](https://en.wikipedia.org/wiki/5_Whys)?" a lot. Ask "why?" until you have a requirement. Then find solutions on your own. You are here to find solutions, not the stakeholders. They are here to tell you what they need and want, but you are also here to ask "why" until you have all requirements and then prioritise them and estimate time needed to fulfil. 

Requirements engineering is very important for programmers. It's also important to be able to write contracts. How will you make a contract when you don't know what you must deliver? How can you ask for the money when there's no basis for acceptance testing? As a programmer you need to be able to create a system that does exactly what the stakeholder wants or you won't get paid. For your success this is more important than clean code or best use of algorithms. For success you still have to do it *right*, but it's more important to do the *right thing*. Bugs can be fixed, but if your design is not based on the requirements you'd have to start from scratch. Your clients will not give you a second chance.

Since Scrum and agile programming are becoming more popular other terms are used, such as "stories" and "backlog items". Since those items are not always clearly defined requirements, we don't say that the backlog is a list of requirements. A backlog item is more generally defined as something that is [_needed to improve the product_](https://www.scrum.org/resources/what-is-a-product-backlog). Items in the backlog can be ordered but it is often still necessary to refine them before a development team can start working on them. This makes sense when the market is changing quickly and priority must be determined before it's even clear what exactly is to be done and how.

Conclusion: 
Requirements are important because they tell you what you have do for the project to be a success. But waiting until a list of requirements is finished would take too long. Do the right thing! Do it right! Be agile! Don't lose focus!

## Questions on strings.

We answer them here: [Strings in Java](./Strings-in-Java)    
This also covers character sets, Unicode, string encoding and manipulation, etc. 

## Questions on databases.

See https://github.com/Javagroup123/group/wiki/Databases    
This covers SQL, storing of passwords and images, no-SQL, relational algebra etc.   

## Questions on security.

We don't really cover this here. Security is important but not easy. it takes lots of experience and a certain way of thinking to become a security expert.    
However, there's [*How do I store credentials in a database?*](./Databases#how-do-i-store-credentials-in-a-database) in the FAQ on databases. 

## Questions on generics.

Most online tutorials on generics are so bad, that they will only confuse you and teach you misinformation ([here's why](https://humanoid-readable.claude-martin.ch/2014/07/30/blogs-about-programming-suck/)). Generics are not about collections. Generics are not templates. Wildcards are way more confusing if you learn about them from bad tutorials than they would be if you followed a good book or tutorial made by professionals.  

To learn it you can use the tutorial by Oracle:  
https://docs.oracle.com/javase/tutorial/java/generics/

You will probably still have many questions and so we simply link to the best FAQ by the best expert on that topic:  
http://www.angelikalanger.com/GenericsFAQ/JavaGenericsFAQ.html

## Questions on lambda expressions.

They are available since Java 8 and we have a FAQ about them:  
https://github.com/Javagroup123/group/wiki/Lambda-Expressions

## Questions on regular expressions.

Just like with generics, there is a lot of confusion on this because there are so many misleading online tutorials ([more on this](https://humanoid-readable.claude-martin.ch/2014/11/25/regular-expressions/)). 

So to make this clear: **Regular expressions are not fancy search patterns!**

They define a **finite state machine**, that accepts words, which form a **regular language**. And such a language can be used to search words in a string. That's one possible application.

**Save yourself the confusion and use the official tutorial:**  
https://docs.oracle.com/javase/tutorial/essential/regex/

Or buy a good book. Since they are based on regular languages and finite state machines, it could be a book about **discrete mathematics** that covers regular expressions too. You won't understand a thing if you don't know anything about formal languages, state machines, set theory, graphs, and propositional logic. 

Here are some more useful links on *regexps*:
* http://regex101.com – Interactive Online Regex Tester
* http://regexcrossword.com – Fantastic World of nerdy Regex Fun
* http://www.regular-expressions.info – The Premier website about Regular Expressions

## How do I prevent my Java code from being decompiled

The simple answer is : You can't do it, you can make the task harder, but there is always ways to figure it out.
You need to rethink the design and logic and see if your code is really worth protecting. If there is proprietary business logic and data, you can consider patenting it. Or you can ship your code with an iron clad EULA. Speak to a lawyer on that, as different countries will have different laws.

How to make the job harder.  Points 1, 2 are recommended while 3, 4 are not. 

1. SAAS : Instead of providing the code on the system, provide it as a service. You host the software on your own system and provide a GUI (Web/Web Start/Rest Endpoints etc) to access it.

2. Code Obfuscation ( https://en.wikipedia.org/wiki/Obfuscation_(software) ) : You can use some tools like yGuard/Proguard/Zelix etc. to obfuscate your code.

3. Encrypted Jar : Encrypt your jar and then use a custom class loader that does the decryption at runtime. This process is not recommended as the code won't work on all JVM's.

4. Native AOT Compiler : Use something like Excelsior JET ( https://www.excelsiorjet.com/ ) that will compile your Java Code as a native binary.


## How do I get started with web development

Web development includes HTML, CSS, JavaScript/ECMAScript, CSS, CSS Libraries (Bootstrap, Foundation etc), JavaScript Libraries and Frameworks (jQuery, React, Angular etc).

You should not learn any of these without understanding the basics first. The basics include: 

1. TCP/IP
2. HTTP
3. Browsers (e.g. Chrome)
4. HTML
5. CSS
6. JavaScript
7. Ajax
8. Developer Tools (e.g. Chrome Dev Tools)

[W3Schools](https://www.w3schools.com) is a great starting point to learn all of these. However its scope is limited to get you started. But note that W3*Schools* is not [W3C](https://www.w3.org/). The World Wide Web Consortium (W3C) is the former maintainer of the HTML and current maintainer of the CSS standards. Now HTML is maintained by [whatwg.org](https://whatwg.org/). They both write specifications for web technologies. [MDN](https://developer.mozilla.org/en-US/) by Mozilla is a comprehensive tutorial that covers most of the aspects of the Web Development basics. There are more resources to help you learn in depth (as below).

See also: 
* [Recommended Books > Web Development](https://github.com/Javagroup123/group/wiki/Recommended-Books#web-development)
* [Java ≠ JavaScript](./Java-≠-JavaScript)