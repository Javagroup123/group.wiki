# What is a Stack Trace?

The Stack Trace is the state of the JVM call stack. You can inspect it when an exception was thrown. It will start with the method in which the [throw](http://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html "How to throw exception") keyword was used and usually goes back to the main method of the application (if it was thrown in the main thread). This allows you to find the source of the problem.

Always [post your code and the complete stack trace](./How-To-Paste-Source-Code), if you want others to help you fix your code!

# How to print a Stack Trace

First you need to catch an exception (or error) using a catch block. Then you can just invoke the method _printStackTrace_ on the exception.  
This prints the stack trace to the standard error stream. So in most cases you can see it in the console window in which your application is running.

<pre>
  try {
    // some code here
  } catch(Exception e) {
    e.printStackTrace();
  }
</pre>

Just wrap the try-catch-block around your code (for example in the main method).

Note that you can also use a logging system to log such exceptions. They can be configured while the use of _printStackTrace_ can not.

The output looks something like this:

<pre>java.lang.IndexOutOfBoundsException: Index: 10, Size: 0
 	at java.util.LinkedList.checkElementIndex(LinkedList.java:555)
 	at java.util.LinkedList.get(LinkedList.java:476)
 	at com.example.foo.SomeClass.doSomething(SomeClass.java:18)
 	at com.example.foo.SomeClass.main(SomeClass.java:10)</pre>

It will give you:

*   The type of the exception (`IndexOutOfBoundsException`)
*   The message of the exception (`Index: 10, Size: 0`)
*   File name and line number (`LinkedList.java:5559`)
*   The actual stack trace with more method names and line numbers

If you just want the current stack trace without throwing any exceptions you can use this:

`Thread.currentThread().getStackTrace()`

# Further Reading

*   [docs.oracle.com/javase/**tutorial**/essential/exceptions/](http://docs.oracle.com/javase/tutorial/essential/exceptions/index.html "Lesson: Exceptions")
*   [docs.oracle.com/javase/**specs**/jls/se8/html/jls-11.html](http://docs.oracle.com/javase/specs/jls/se8/html/jls-11.html "JLS: Exceptions")
*   [_Java_ by Walter W. Milner, page 218](http://waltermilner.com/java/java.pdf#page=218 "Exceptions")