## Pointy bracket hell? ant-contrib hell?

Despite being primarily a build tool, Apache Ant is a very practical tool for manipulating files including zip files, copy, resource processing, …​ But if ever you’ve been working with a build.xml file and found yourself a little restricted by all those pointy brackets, or found it a bit weird using XML as a scripting language and wanted something a little cleaner and more straight forward, then maybe Ant scripting with [Groovy](http://groovy-lang.org) might be what you’re after.

## Hmm, Groovy... But what is Groovy?

[Wikipedia](https://en.wikipedia.org/wiki/Groovy_(programming_language)) explains it:
> Apache Groovy is an object-oriented programming language for the Java platform. It is a dynamic language with features similar to those of Python, Ruby, Perl, and Smalltalk. It can be used as a scripting language for the Java Platform, is dynamically compiled to Java virtual machine (JVM) bytecode, and interoperates with other Java code and libraries. Groovy uses a Java-like curly-bracket syntax. Most Java code is also syntactically valid Groovy, although semantics may be different.

## How easy is it?

[This page](http://groovy-lang.org/scripting-ant.html) is a very good introduction to Ant scripting in Groovy.
A short example on how to execute an OpenEdge procedure in Groovy:
```groovy
def ant = new AntBuilder()          
ant.taskdef (resource: 'PCT.properties')

ant.PCTRun(procedure: 'updateCustomers.p', dlcHome: '/usr/dlc') {
  DBConnection(dbName: 'sports2000', dbDir: '/db/prod')
}
```

And a longer example on how to execute the same procedure on each OpenEdge database in a directory:
```groovy
new File('databases').traverse(type: FileType.FILES, nameFilter: ~/[a-z]*\.db/, maxDepth: 2) { db ->
  ant.PCTRun(procedure: 'updateCustomers.p', dlcHome: '/usr/dlc') {
    DBConnection(dbName: db, hostName: 'localhost', portNumber: '${db}-prod')
  }
}
```