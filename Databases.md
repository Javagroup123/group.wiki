# FAQ: Databases
<!-- TODO : GROUP BY, view, procedure  -->

This FAQ page only answers questions about databases (relational or NoSQL). See the [main FAQ page](./FAQ) for other FAQ questions and answers.

## Which database should I use?

Assuming that you are using Java, you can just use [Java DB]. Or any similar Java-based database, such as HSQLDB. They are written in Java and they are easy to use. You don't need to run a service and users don't need to install anything.

[Java DB]: http://www.oracle.com/technetwork/java/javadb/overview/index.html "Oracle's distribution of Derby database"

If you need a [DBMS](#dbms) that runs as a service (for example on a server), you can use MySQL or PostgreSQL. Note that you need to be able to install and manage a service. So it requires basic knowledge about system administration.

If you want to store documents (images, audio, letters, xml etc.) you need a database for that and a file system is just that. See [below](#how-do-i-store-images-in-a-database). There's almost always a database specialized for what you need.

Once you have decided which [DBMS](#dbms) you're using, you should read the "getting started" guide on the website of the vendor. Here are some examples:
* <http://dev.mysql.com/doc/mysql-getting-started/en/>
* <https://www.postgresql.org/docs/9.5/static/tutorial-start.html>
* <http://docs.oracle.com/javadb/>
* <http://hsqldb.org/web/usagelinks.html>

**Do not use Microsoft Access.** Access has the reputation of not being a *real* database. It's a real standalone DB and actually more than that, since it offers visual forms and VBA scripting. But it's not the same as a database server, it uses non-standard SQL and it's marketed at non-IT-people. The aforementioned databases are much better. And if you like Microsoft products, you should just use *[Microsoft SQL Server][mssql]*.

[mssql]: https://www.microsoft.com/en-us/cloud-platform/sql-server "Microsoft SQL Server: data sheet"

## How can I connect to my database?

If you plan on running your database on a server and the application on the user's computer, you should not connect directly. Instead you should use an API, based on something like REST or SOAP. However, as a student you might just want to get your system running and so, if security doesn't matter, you can connect directly using [JDBC]. But then this is a question about networking (domains, firewalls, port forwarding etc.), which is not yet covered by this FAQ.

To directly connect to a database from Java you use [JDBC] in most cases. Read the manual of your database system to see how you can use JDBC and what other alternatives there are. You might need a special JDBC driver (e.g. *Connector/J* for MySQL).  

Official JDBC Tutorial: https://docs.oracle.com/javase/tutorial/jdbc/

## How do I store credentials in a database?
The simple answer is : **You don't!**  
That doesn't mean that it's not an option to store *salted hash values* of passwords in a database (see below). That might be a good solution for some systems. But without knowing your security requirements we can't tell you how to do it. Even if you do a simple system, you have a responsibility toward your users. 

### So what are my options?  
* Use a service based on *OAuth* or *OpenID*
* Use a security framework, such as *Apache Spiro*
* Let a team of security experts do it for you
* Do it yourself, knowing that it might not be secure

### How do I hash passwords?
First off: **NEVER USE MD5 OR SHA1!** The same goes for all other outdated, insecure hashing algorithms, especially those you wrote yourself. If you have a book that recommends a certain algorithm, trash it so it can be recycled for something better. A good book would tell you to use something that is currently secure. 

It's important that you understand that passwords aren't secured just because you use some hash. You need to salt the data, you need to make sure you prevent timing attacks, you must always use modern, secure algorithms, and you should not just follow some crappy online tutorial written by amateurs.  
It would be too much to explain all this in a simple FAQ, so we simply link to the following site.   
Read this very carefully:  
https://crackstation.net/hashing-security.htm

## How do I store images in a database?

There are two approaches (assuming you mean a relational database):

1. Store the image in a column of type [BLOB] = **b**inary **l**arge **ob**ject.
2. Store the image as a separate file in a folder somewhere. In the database have a text column, containing the path and file name of the image.

Method 1 will mean the database size is very large (but no larger than method 2 if you add the folder size) and complete backups/SQL dumps take a long time.
Method 2 means the database itself is not complete. So if you backup or move the database, you need to backup or move the image folder as well.

A file system is a tree-structured database for files. So you already have what you need. But it doesn't allow you to easily store any metadata other than file names (although you could also store a JSON file per data file) and you might get bad performance when there are too many files in one folder (a folder is a list of file names and inode numbers).  
Another option is to use a database that is actually designed to store documents including meta data. This could still mean that you need two databases: *relational* (SQL) and *document* (BSON or similar format).

## What is SQL injection and why should I care?
Attackers can inject code into your [SQL] [queries], if you do not protect your code against this kind of attack. It might be possible to read secret data or to delete/manipulate existing data. In some cases the attacker can even get admin rights. 

It's easy to protect your system from this kind of attack by using [prepared statements](#prepared-statement). Read a good book on this topic to learn securing your system. An FAQ, like this one here, is not enough to learn this.

```java
// Assume we already have a connection to the RDBMS:
Connection conn = getConnection();

// vulnerable code:
String query = "SELECT * FROM users WHERE name = \"" + params.get("name") + "\" AND password = \"" + params.get("password") + "\"";
try(Statement stmt = conn.createStatement()) {
  stmt.executeQuery(query);
  // ...
}

// using prepared statement:
String query = "SELECT * FROM users WHERE name = ? AND password = ?";
try(PreparedStatement ps = conn.prepareStatement() {
  ps.setString(1, params.get("name"));
  ps.setString(2, params.get("password")); // Still needs hashing!
  try (final ResultSet resultSet = ps.executeQuery()) {
    // ...
  }
}
```

In this example the attacker would just set *name* to 'admin" --', which will find the admin account and ignores the password (everything behind -- is just a comment). The example still lacks [hashing](#how-do-i-store-credentials-in-a-database), but at least it's not possible to just inject SQL code. And it's much cleaner code.

## What is *normalization*?
[normalization]: #normalization
When you design your database you should try to get a clean design. All columns should be atomic and it should not have any redundancies. You also need to define the [keys] for each [table]. 

Beginners usually fail to create normalized databases. Read your text book for more on this. It will teach you to remove all redundancies and you can learn how to analyse tables to find the best candidate for your primary [key] and alternate keys. 

keywords: *normal form, 1NF, 2NF, 3NF, normalisation, Edgar F. Codd*

## Database glossary

### associative table
[associative table]: #associative-table
[associative]: #associative-table
A [table] used for many-to-many [relations]. Each row in the associative table models a relation between one [row] of *table A* and one row of *table B*. Such a table usually only has three [columns]: `(id, keyA, keyB)`  
Examples are: `user ↔ role;` `actor ↔ film;` `author ↔ book;` 

### BLOB
[BLOB]: #blob
A **b**inary **l**arge **ob**ject is used to store binary data into a database. Most columns are text or number values, but some data needs to be stored as binary. The data is a sequence of octet-bytes.

### catalog
[catalog]: #catalog
In JDBC this is the name of a set of tables and other objects. Usually this is called a *database*. Often each application that connects to a [DBMS] uses its own catalog/database, which contains all objects, such as tables, views etc.

### clause
[clause]: #clause
Components of [statements], such as [*WHERE-clause*](#sql). Do not confuse with *Santa Claus*.

### column 
[column]: #column 
[columns]: #column
A column (also know as attribute) is one value of a [row]. The column is defined in the [schema] of the [table] and each row of that table consists of all those columns.  

### database 
[database]: #database
A database is an organized collection of data. Usually this is a set of tables, views, procedures, and other objects. It has a name and some kind of location, but it could be distributed over many computers.  
The term is sometimes short for *database management system* (DBMS) is a computer software application. For example in the question "Which database should I use?".  
See also: [catalog], [DBMS]

###  DBMS
[DBMS]: #dbms
A *database management system* (DBMS) is computer software to manage databases. It's the software (standalone or running as a service) that contains the databases. If it's a [relational] database, it's called a [RDBMS].  
See also: [database], [catalog], [RDBMS].

### database management system
See [DBMS] and [RDBMS].

### expression 
[expression]: #expression
[expressions]: #expression
Like in programming languages, they produce some value. Often those are scalar values, such as numbers, but in [SQL] an expression can return a set of [rows]. A sub-[query] is an expression that returns a [result set], which can be used in another query.

### foreign key
[foreign key]: #foreign-key
A foreign key is an attribute, or set of attributes, within one
[table] that references some unique key of another table. Usually it's the primary key of the referenced table, but it could be any candidate key (minimal superkey). This is used to model a one-to-many [relationship], where the referencing table can hold many rows that are linked to a single row in the referenced table. 

### Java Database Connectivity
See [JDBC].

### JDBC
[jdbc]: #jdbc
*Java Database Connectivity* (JDBC) is an application programming interface (API) to access databases from Java. With JDBC it's easy to switch from one DBMS to another.  
Here's the official tutorial: http://docs.oracle.com/javase/tutorial/jdbc/

### JPA
[jpa]: #jpa
See [ORM](#orm)

### join
[join]: #join
In a [relational] database you can *join* [table]s. This is a binary operator (⋈) in [relational algebra], and in [SQL] you just use the keyword `JOIN`. But there are different types of *join*. 

Read your text book to learn them all. This topic is often very confusing to beginners. You might want to read up on set theory and its operators first. It looks like the [DBMS] just puts two tables together. But it's really an operation on the elements of the tables (Which are sets of rows). The formal definition is that of all possible pairs of rows, the ones that match the given [predicate] will be put into the result set. That's why the DBMS must know many tricks for optimization, so that it doesn't actually have to match each row of one table with each row of the second. This would almost always take way too long. 

### key
[key]: #key
[keys]: #key
A key is used to define which [columns] (attributes) of a [table] are required to identify a [row]. Often you will see tables with a single unique column (id). But a key (even the primary key) could consist of many columns.

### NoSQL
[NoSQL]: #nosql
Any database management system that isn't [relational](#relational) falls under the category *NoSQL*. It can stand for *no SQL* or *not only SQL*. Such a database can store data in a tree structure (XML, JSON) or as a large hash map. 

It is always possible to convert NoSQL database to a relational database. The other way might not be possible, if the NoSQL database doesn't allow all kind of structures. 

See: [RDBMS]

### *NULL*
[null]: #null
In [SQL] `NULL` is a special value, which does **not** represent a null pointer! It's rather an indication that the value is not there (*missing, unknown*). That's why `NULL` compared with `NULL` is `NULL`, which is not `TRUE`. So you need to use `x IS NULL` or `x IS NOT NULL` instead. Example:
```SQL
SELECT * FROM mytable WHERE colxy = null; -- this does not work! result set is always empty.
SELECT * FROM mytable WHERE colxy IS null; -- finds all that have no known value for colxy
```

Not all columns can be `NULL`. The schema must explicitly state that a column can be `NULL`. But `NULL` can occur in [joins](#join) as well. A `LEFT JOIN` will use `NULL` for all columns of the *right* table, if there's no matching row in it. 

### ORM
[ORM]: #orm
Object-relational mapping (ORM) technique for converting data from a relational database to objects and vice versa. [JPA] is a specification, implemented by Hibernate ORM, EclipseLink, and OpenJPA, which allows easy ORM in Java. With JPA you can use annotated Java classes to define your model. The framework will create the database and use it to persist your objects.

Tutorial: https://docs.oracle.com/javaee/7/tutorial/partpersist.htm

### object-relational mapping
See [ORM](#orm)

### predicate
[predicate]: #predicate
In mathematics, a *predicate* is a function that returns true of false. In [SQL] it's any [expression] that can be used to filter rows ([WHERE]) or for a [JOIN] clause. When writing predicates you should be aware that *[null]* is different in SQL than it is in Java.

### prepared statement
[prepared statement]: #prepared-statement
A prepared statement is a query that is prepared (i.e. compiled and ready to execute), but some values are not yet set. You can set them as parameters and then execute the query. Then you can reuse it with different values.   
This also helps against [SQL injection](#what-is-sql-injection-and-why-should-i-care).

### query
[query]: #query
[queries]: #query
A query is a [statement] used to retrieve information from a database. The query returns a [result set] with the requested information. So they usually start with [`SELECT`](#sql) in [SQL].

### relation
[relations]: #relation
It's defined as a set of [tuples] in academic works on [relational] databases. So it's just a fancy word for a [table]. 

### relational 
[relational]: #relational
A database that manages rows (tuples) of data and their relations. All you have is a set of tables, which are sets of tuples. Other databases use other structures. A file system for example uses a tree structure. Other database systems just manage huge hash maps.   
See: [relational algebra], [associative table]

### relational algebra
[relational algebra]: #relational-algebra
*Relational algebra* is the theoretical foundation for [relational] databases. First described by Edgar Frank Codd, inventor of the relational model. 

### relationship
[relationship]: #relationship
The tables in a database have relationships. That could be *one-to-many* (1:n) using a [foreign key] or *many-to-many* (n:m) using an *[associative table]*.  

###  RDBMS
[RDBMS]: #rdbms
A [DBMS] that manages [relational] databases.

### relational database management system
See [RDBMS](#rdbms).

### result set
[result set]: #result-set
[result sets]: #result-set
A set of rows. In practice it's actually in a certain order and in SQL the rows do not even need to be unique, so it's really a list, not a set. You get a result set when you execute a [query] that has a result (i.e. [`SELECT`](#sql)). You then iterate over the *set* to get all rows.

### row
[row]: #row
[rows]: #row
A *row* is one *[tuple]* in a set, which can be the data of a [table] or the [result set] of a [query]. It contains all the values of all [columns]. 

### schema
[schema]: #schema
[schemata]: #schema
[schemas]: #schema
The schema is the blueprint of a [table](#table). It uses some formal language (usually [SQL](#sql)) to describe the table with its [columns](#column).

### SQL 
[sql]: #sql
[UPDATE]: #sql
[INSERT]: #sql
[DELETE]: #sql
[WHERE]: #sql
SQL stands for *Structured Query Language*. It's not an open standard, but you can use it for free since most [RDBMSes](#RDBMS) use it. However, they extend the SQL standard by proprietary functionality.    
While it basically is the formal language used for [relational algebra], its keywords are different from those used in [relational algebra](#relational-algebra). 

* `SELECT` : This defines which columns are to be used, and their order, to create the [rows] of the [result set]. In [relational algebra] this is called *projection*.
* `UPDATE` : Update [rows] in a [table]. This can alter one or more columns of one or more rows (or even zero rows if none match the criteria). But it can not add or remove existing rows.
* `INSERT` : Add [rows] to a [table]. 
* `DELETE` : Remove [rows] from a [table]. 
* `WHERE` : The where-[clause] is used to define a restriction by giving a [predicate]. Most queries are applied to a table and so there must be a restriction, so that the [rows] are filtered  beforehand.  
In [relational algebra] this is called *selection*.

### statement
[statement]: #statement
[statements]: #statement
From SQL-92:  
> An SQL-statement is a string of characters that conforms to the format and syntax rules specified in this international standard.

A [query] is a statement that returns a [result set].

### structured query language
See [SQL].

### table
[table]: #table
[tables]: #table
A table is a collection of related data, consisting of [columns] and [rows]. Usually a table is inside a [catalog]. Most tables are persisted on a local disk, but it is usually possible to create a table *in memory*, which is only temporary. A [schema] is used to describe and create a table.

### tuple 
[tuple]: #tuple
[tuples]: #tuple
In a [table] and in a [result set] each [row] is a tuple. The term is used in [relational algebra]. 
