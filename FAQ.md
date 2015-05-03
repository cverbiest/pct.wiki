# Introduction

This page summarize frequently asked questions (and answers) around build automation with Ant, PCT and OpenEdge. 

### How to report bugs

* Please use the Issues page on GitHub.
* Always include your version of PCT and OpenEdge ; you can easily get this information by including the following statements in your build.xml :
```xml
 <PCTVersion />
 <ProgressVersion dlcHome="${DLC}" fullVersion="dlc.version.full" />
 <echo message="${dlc.version.full}" />
```
Which will give you :
```
[PCTVersion] PCT Version : jenkins-Dev1-PCT-376
     [echo] OpenEdge Release 11.5 as of Fri Dec  5 19:02:15 EST 2014
```
* Include a verbose log of your problem, by using `ant -v`
* Include if possible a PCT verbose log of your problem, by adding verbose="true" in your PCTRun or PCTCompile statement
* If you have a problem with [[PCTCompileExt]], first verify that [[PCTCompile]] works correctly.