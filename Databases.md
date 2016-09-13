# FAQ: Databases

This FAQ page only answers questions about databases (relational or no-sql). See the [main FAQ page](./FAQ) for other FAQ questions and answers.

## How do I store credentials in a database?
The simple answer is : **You don't!**  
That doesn't mean that it's an option to store salted hash values of passwords in a database (see below). That might be a good solution for some systems. But without knowing your security requirements we can't tell you how to do it. 

### So what are my options?  
* Use a service based on OAuth or OpenID
* Use a security framework, such as Apache Spiro
* Let a team of security experts do it for you
* Do it yourself, knowing that it might not be secure

### How do I hash passwords?
First off: **NEVER USE MD5!** If you have a book that recommends it, trash it so it can be recycled for something better.   It's important that you understand that passwords aren't secured just because you use some hash. You need to salt the data, you need to make sure you prevent timing attacks, you must always use modern, secure algorithms, and you should not just follow some crappy online tutorial written by amateurs.  
It would be too much to explain all this in a simple FAQ, so we simply link to the following site.   
Read this very carefully:  
https://crackstation.net/hashing-security.htm

## How do I store images in a database?

There are two approaches (assuming you mean a relational database):

1. Store the image in a column of type BLOB = **b**inary **l**arge **ob**ject.
2. Store the image as a separate file in a folder somewhere. In the database have a text column, containing the path and file name of the image.

Method 1 will mean the database size is very large (but no larger than method 2 if you add the folder size) and complete backups/SQL dumps take a long time.
Method 2 means the database itself is not complete. So if you backup or move the database, you need to backup or move the image folder as well.

A file system is a tree-structured database for files. So you already have what you need. But it doesn't allow you to store any metadata other than file names and you might get bad performance when there are too many files in one folder (a folder is a list of file names and inode numbers).  
Another option is to use a database that is actually designed to store documents including meta data. This could still mean that you need two databases: *relational* (SQL) and *document* (BSON or similar format).
