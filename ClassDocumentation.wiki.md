# ClassDocumentation task -- `<pct:classdocumentation />`

## Description

Generates XML documentation from OpenEdge classes. An example of generated documentation is available [here](http://riverside-software.fr/pct/OpenEdge.DataAdmin.Binding.DataAdminContext.xml) (full documentation for OpenEdge.DataAdmin package is available [here](http://riverside-software.fr/pct/class_documentation.zip)).

Comments have to be written using a specific syntax to be parsed correctly; documentation is [here](StandardCommentBlock.md).

## Requirements

This task requires JAR file oe\_common\_services.jar in your classpath. This JAR file is located **inside** `%DLC%\oeide\Architect_repo\plugins\com.openedge.pdt.core_XXX.jar` (for 11.1, it may be a different path for previous versions). Remember that JAR files are in fact ZIP files, so use an appropriate tool to extract the content. You'll need an OpenEdge Architect licence to have those files installed.
Please note the following requirement :
  * PCT 178 requires oe\_common\_services from 11.1
  * PCT 179+ requires oe\_common\_services from 11.2 or 11.3
  * PCT 188+ requires oe\_common\_services from 11.3.2 (not tested with previous versions)
  * No support for ClassDocumentation in PCT below 178

Drop the JAR file in `${ANT_HOME}/lib` or call Ant with `-lib /path/to/oe_common_services.jar`. Please note that oe\_common\_services.jar from 11.4 is not supported yet.

Task isn't declared in the same .properties file as the other tasks. You'll need to add this line to your build.xml :
```
  <taskdef resource="extras.properties" />
```

## Preprocessing

It's recommended to generate documentation from preprocessed source. Use preprocessDir attribute of PCTCompile task to generate preprocessed classes, then use ClassDocumentation on this directory.

### Parameters

| **Attribute**| **Description**| **Type**| **Requirement**| **Default value**|
|:-------------|:---------------|:--------|:---------------|:-----------------|
|destDir       |Directory where to put XML files|File     |Required        |No default value  |
|encoding      |Use specified encoding when reading source files. Not yet implemented|String   |Optional        |No default value  |

ClassDocumentation inherits attributes from [PCT](PCT.md).

## Parameters as nested elements

### fileset

Adds a file set

## Bugs

This task is work in progress, so report bugs on the [PCT bugtracker](http://code.google.com/p/pct/issues/list).

## Examples

```
<PCTCompile destDir="build" preprocessDir="preprocess" dlcHome="${env.DLC}">
  <fileset dir="src">
    <include name="**/*.cls"/>
  </fileset>
  <propath>
    <pathelement path="src"/>
  </propath>
</PCTCompile>
<ClassDocumentation destDir="doc" dlcHome="${env.DLC}">
  <fileset dir="preprocess" includes="**/*.cls" />
  <propath>
    <pathelement path="preprocess" />
  </propath>
</ClassDocumentation>
```

Compiles every .cls in src directory (and subdirs) in build directory, generates preprocessed classes in preprocess directory, then generate XML documentation from the preprocessed classes.