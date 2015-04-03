# PLFileSet

## Description

A `<plfileset>` is a special form of a `<fileset>` which can be used to extract files from a procedure library.

## Parameters

| **Attribute**| **Description**| **Type**| **Requirement**| **Default value**|
|:-------------|:---------------|:--------|:---------------|:-----------------|
|src           |Specify a PL file whose contents will be extracted|File     |Required        |No default value  |

## Parameters as nested elements

None

## Examples

```
<!-- Don't forget to declare types -->
<typedef resource="types.properties" />

<target name="copy">
  <copy todir="destDir">
    <plfileset src="${DLC}/gui/adeuib.pl" includes="**/*.r" />
    <!-- You can mix plfilesets with any other fileset type -->
    <fileset dir="build" includes="**/*.r" />
  </copy>
</target>
```
Will extract any .r files from `$DLC/gui/adeuib.pl` to destDir