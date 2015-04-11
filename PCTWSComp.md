## Description

Converts Webspeed HTML files to .w

## XML namespace

```<pct:webspeed />```

## Parameters

| **Attribute**| **Description**| **Required**|
|:-------------|:---------------|:--------|
|destDir       |Directory where to put .w files| ✔ |
|failOnError   |If task should end after a failed file transformation. Default value is false.| |
|forceCompile  |Always rebuild every HTML file. Default value is false| |
|Debug         |Adds debug to e4gl-gen.p options. Default value is false| |
|KeepMetaContentType|Adds keep-meta-content-type to e4gl-gen.p options. Default value is false| |
|WebObject     |Adds web-object to e4gl-gen.p options. If false, adds include option. Default value is true.||

PCTWSComp inherits attributes from [[PCT]] and [[PCTRun]].

## Parameters as nested elements

### [Fileset](http://ant.apache.org/manual/Types/fileset.html)

Adds a file set to the file list to compile

## Examples
```xml
<PCTWSComp destDir="build" dlcHome="${env.DLC}">
  <fileset dir="." includes="test.html" />
</PCTWSComp>
```
Converts test.html and put test.w in build directory.