# How To Convert Jar To Exe?

We get this question a lot. The question is always about “exe”-files. So obviously it always comes from users of the Microsoft Windows Operating System. The question is rather vague so there is no clear answer. We do not know your goal, so we can’t tell you what the best option is for you.

This post lists alternative questions and their answers.

## How do I deploy my Java application?

Here’s the official tutorial:  
[Trail: Deployment](http://docs.oracle.com/javase/tutorial/deployment/)

A “Self-Contained Application” is probably what you want. This explains how to use the _Java Packager tool_. It let’s you create packages for Mac and Linux too.

## Where’s the “exe”?

Whenever you start a Java application you run the “java” command. That is “java.exe” and so you already have an “exe”. No need to convert anything. The user will have to install a JRE (including “java.exe”) and you just provide a “jar”-file.

## How do I make an “Installer”?

You may want to deploy an executable program that will “install” your application (and a JRE) on the users computer. The format for Windows is “MSI” but sometimes the installer is a Win32-executable.

For that you can use any application that does that. Use the [Java Packaging tools](http://docs.oracle.com/javase/tutorial/deployment/selfContainedApps/index.html "Deploying Self-Contained Applications") (included in the JDK) or just search the web and you will find software such as “IzPack” and “Install4J”.

## Can I compile Java Source Code to Machine Code?

That’s not impossible. You just need a compiler, obviously. But why would you want that? It will run much better on a JVM that can optimize your code at runtime. The reason this is hard to answer is because it is hard to understand why anyone would want this.

## How do I get my App into the Windows Store?

Ask Microsoft!  
Here’s a link that could help:  
[Publish to the Windows Store](http://msdn.microsoft.com/library/windows/apps/dn745656.aspx)