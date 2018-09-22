# How To Convert Jar To Exe?

We get this question a lot. The question is almost always about “exe”-files. So obviously it always comes from users of the Microsoft Windows Operating System. The question is rather vague so there is no clear answer. Sometimes it's about obfuscation or about deployment in general. We do not know your goal, so we can’t tell you what the best option is for you.

This wiki page tries to answer all possible questions that are related to deployment.

## Common Misconceptions

Many think there will be benefits from a conversion to exe. But that's not the case.

### Will it run faster?

Why would it? A modern JVM will optimize the code at runtime. You can't know on what exact hardware the code will run when you precompile the code. And you still need all the memory management of a JVM. However, there are technologies that will optimize bytecode by removing unused code and using shorter names for types and methods. For this kind of optimization you can try ProGuard or yGuard.

### Will it be secured against code inspection?

People can still easily decompile your code and see secret keys/passwords and the inner workings of you application. For security it doesn't do much other than a bit of obfuscation. For this kind of obfuscation you can try ProGuard or yGuard. Or run your code on a server.

### Isn't a single File better?

You can always deploy your application as a single package (see below) with all dependencies, including a JVM. Having a single executable file doesn't really make things easier. The user would still expect that a package is installed so that it is registered on the desktop environment and can be found by the system search function. Deployment is described below.

However, the creators of [launch4j](http://launch4j.sourceforge.net/) argue that a single exe is better. Somehow it is supposed to be "lightweight" (but a JVM still needs to be bundled and launched) and it supports a splash screen (which the Oracle JVM also does).

# How do I deploy my Java application?

## Java 8 and older: 

Here’s the official tutorial:  
[Trail: Deployment](http://docs.oracle.com/javase/tutorial/deployment/)

A “Self-Contained Application” is probably what you want. This explains how to use the _Java Packager tool_. It let’s you create packages for Mac and Linux too. There are commercial alternatives that do the same and more.

## Java 9 and newer:

Since Java 9 (released in 2017) we have this:  
[Java Platform, Standard Edition Deployment Guide](https://docs.oracle.com/javase/9/deploy/self-contained-application-packaging.htm)  

And you will want to learn about the *javapackager* and *jlink*:  
[javapackager command](https://docs.oracle.com/javase/9/tools/javapackager.htm)  
[jlink command](https://docs.oracle.com/javase/9/tools/jlink.htm)  
## Where’s the “exe”?

Whenever you start a Java application you run the “java” command. That is “java.exe” and so you already have an “exe”. No need to convert anything. The user will have to install a JRE (including “java.exe”) and you just provide a “jar”-file.

## How do I make an “Installer”?

You may want to deploy an executable program that will “install” your application (and a JRE) on the users computer. The format for Windows is “MSI” but sometimes the installer is a Win32-executable.

For that you can use any application that does that. Use the [Java Packaging tools](http://docs.oracle.com/javase/tutorial/deployment/selfContainedApps/index.html "Deploying Self-Contained Applications") (included in the JDK) or just search the web and you will find software such as “IzPack” and “Install4J”.

## What about Updates?

Application updates are your responsibility. You can have your application check some web API (i.e. REST) to see what the current version is and notify the user if there's an update available. The user can then download the latest package and install it (or you let your application download the file). 3rd party solutions, such as Install4J already handle updates. That's a bonus feature such commercial products offer.

# Other Options

## Can I compile Java Source Code to Machine Code?

That’s not impossible. You just need a compiler, obviously. But why would you want that? It will run much better on a JVM that can optimize your code at runtime. The reason this is hard to answer is because it is hard to understand why anyone would want this.

## Alternative Virtual Machines

The JVM by Oracle isn't the only one that can run Java code. There are alternative JVMs. But don't forget that since Java 9 you have modules and you can create a custom VM for your application (see [jlink](https://docs.oracle.com/javase/9/tools/jlink.htm)). You might want to see if **LLVM** is an acceptable alternative for you. It's still a VM but with a smaller footprint. Or switch to Android Runtime and Kotlin. 

## Consider using a non-Java front-end

You can run all your Java code on a server and let the user connect to it. Then the back-end is Java, but the front-end is something else. It can be a native application (using some technology that is better suited for the users device) or something that is cross platform, like HTML in a web browser, or C++ and Qt. The users will have to be online to use your system.

# How do I get my App into the Windows Store?

Ask Microsoft!  
Here’s a link that could help: [Publish to the Windows Store](https://dev.windows.com/en-us/publish)