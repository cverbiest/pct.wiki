## Description

Compiles OpenEdge procedures and classes.

## XML namespace

```<pct:compile />```

### Parameters

| **Attribute**| **Description**| **Required**|
|:-------------|:---------------|:-----------------|
|destDir       |Directory where to put compiled code|✔|
|minSize       |Boolean value of `MIN-SIZE` option. Default value is false| |
|MD5           |Boolean value of `GENERATE-MD5` option. Default value is false| |
|streamIO      |Boolean value of `STREAM-IO` option. Default value is false| |
|v6Frame       |Boolean value of `V6FRAME` option. Default value is false| |
|runList       |True to generate a `.run` file for each compiled file, which summarizes RUN statements| |
|listing       |Boolean value of `LISTING` option. Generated file name is identical to source file name, and is stored in `xrefDir`. Default value is false| |
|listingSource |Generates listing file from preprocessed source code (value `preprocessor`) or from standard source code (empty value or not defined).| |
|preprocess    |Boolean value of `PREPROCESS`attribute. Generated file name appends .preprocess to source file name, and is stored in `preprocessDir`. Default value is false.| |
|preprocessDir |Target directory where preprocessed files are written. Default value is `<destDir>/.pct` | |
|debugListing  |Boolean value of `DEBUG-LIST` option. Generated file name appends .dbg to file name, and is stored in `debugListingDir`. Default value is false.| |
|debugListingDir|Target directory where debug listing files are written. Default value is `destDir/.pct`.| |
|stringXref    |Boolean value of `STRING-XREF`option. Generated file name appends .strxref to source file name. Default value is false.| |
|appendStringXref|Appends `STRING-XREF` to a single file. Default value is false.| |
|keepXref      |Keeps the generated XREF file for each file. Generated file name replaces extension of source file name with `.xref`. Default value is false.| |
|noParse       |Always recompile, and skip XREF generation as well as .crc and .inc files. Default value is false.| |
|xrefDir       |Target directory where PCT files (CRC, includes, preprocess, listing) will be created. Default value is `<destDir>/.pct`.| |
|xmlXref       |Generates XREF in XML format. Default value is false.| |
|forceCompile  |Always compile everything. Default value is false.| |
|xcode         |Compiles using XCODE option. Default value is false.| |
|xcodeKey      |Sets specific key for encrypted procedures.| |
|noCompile     |Just prints files to recompile with the reason why, without executing COMPILE statement. Default value is false.| |
|languages     |Identifies which language segments to include in the compiled r-code. `LANGUAGES` option of the COMPILE statement| |
|textGrowth    |`TEXT-SEG-GROWTH` option of the COMPILE statement. No default value.| |
|multiCompile  |Change `COMPILER:MULTI-COMPILE` attribute. Default value is false.| |
|relativePaths |Use relative paths instead of absolute paths for propath and filesets. Every fileset dir has to be in propath. Default value is false.| |
|progPerc      |Show progression percentage every `x` percent. Default value is 0 (not displayed).| |
|stopOnError   |If set to true, stop compilation as soon as an error occurs. Default value is true.| |

PCTCompile inherits attributes from [PCT](PCT.md) and [PCTRun](PCTRun.md).

## Parameters as nested elements

### fileset

Adds a file set to the file list to compile

## Examples
```xml
<PCTCompile destDir="build" dlcHome="${env.DLC}">
  <fileset dir="src">
    <include name="**/*.p"/>
    <exclude name="test/**"/>
  </fileset>
  <propath>
    <pathelement path="src/include"/>
  </propath>
</PCTCompile>
```
Compiles every .p in src directory (and subdirs) except those from src/test, with PROPATH set to src/include, and put .r in build directory.

```xml
<PCTCompile destDir="build" dlcHome="${DLC}" relativePaths="true">
  <fileset dir="custom" />
  <fileset dir="main">
    <present present="srconly" targetdir="custom" />
  </fileset>
  <propath>
    <pathelement location="custom" />
    <pathelement location="main" />
  </propath>
</PCTCompile>
```
Compiles every file in custom and main directory, but skipping files in main where a file with same name is present in custom. Documentation on `<present>` selector can be found [here](http://ant.apache.org/manual/Types/selectors.html#presentselect).


## Relative paths example
Consider the following file in src/foo/bar/test.p :
```
MESSAGE '{&FILE-NAME}' { foo/test.i }.
```
With the following include inc/foo/test.i :
```
'{&FILE-NAME}'
```
And this build file :
```xml
<path id="compilation.propath">
  <pathelement path="src;inc" />
</path>
<PCTCompile destDir="build1" dlcHome="${DLC}" relativePaths="false">
  <fileset dir="src" includes="**/*.p" />
  <propath refid="compilation.propath" />
</PCTCompile>
<PCTCompile destDir="build1" dlcHome="${DLC}" relativePaths="true">
  <fileset dir="src" includes="**/*.p" />
  <propath refid="compilation.propath" />
</PCTCompile>
```
If you execute build1/foo/bar/test.r and then build2/foo/bar/test.r, you'll see :
```
# Using relativePaths=false
/absolute/path/to/src/foo/bar/test.p /absolute/path/to/inc/foo/test.i
# Using relativePaths=true
src/foo/bar/test.p inc/foo/test.i
```
With relativePaths=false, if you compile the same code in two different directories, you end up with different rcode (CRC and MD5 won't match).
This can also be a problem when using TranMan : it's database contains either absolute or relative paths to file names, and if you have a different name,
TranMan won't find the translation.