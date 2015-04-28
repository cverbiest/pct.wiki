## Description

Creates Progress database.

## XML namespace

`<pct:db_create />`

## Parameters

| **Attribute**| **Description**|
|:-------------|:---------------|
| dbName ‡      |_Database name_ |
|destDir       |Destination directory where to create the database. Default value is the current working directory.|
|schemaFile    |Initial dump file(s) to load into database. Separate dump filenames with commas. Files are resolved first as an absolute path, then relative to base directory. Wildcards are not expanded|
|structFile    |Structure description file.|
|blockSize     |Block size in kilobytes (1, 2, 4 or 8). Default value is 8.|
|noInit        |No initialization of database schema (`procopy emptyX dbName`). Default value is false.|
|codepage      |Copy empty database from a prolang subdirectory. Default value is empty.|
|wordRules     |Assign a specific word rules table to a database (ie runs a `proutil dbname -C word-rules XXX`). This command is run before loading schema (if available). |
|multiTenant   |Enable multitenancy for this database. Default value is false.|
|failOnError   |Only during schema load. Default value is true.|
|collation     |Load collation table (copy from `$DLC/prolang` or `$DLC/prolang/codepage`)|
|cpInternal    |Internal code page|
|newInstance   |Appends `-newInstance` in the procopy command line. Default value is false.|
|largeFiles    |Enable large files for this database. Default value is false.|
|relative      |Appends `-relative` in the procopy command line. Default value is false.|
|auditing      |Enable auditing for this database. Default value is false.|
|auditArea     |Audit tables area name|
|auditIndexArea|Audit indexes area name|
† Only one of those attributes is mandatory ‡ Mandatory attribute

PCTCreateBase inherits attributes from [[PCT]].

## Parameters as nested elements

### [Resource Collection](http://ant.apache.org/manual/Types/resources.html#collection)

Load additional DF files after having created the database.

### [propath](http://ant.apache.org/manual/using.html#path)

Creates a nested propath, and adds it to the implicit propath. The propath is only used during schema update.

### [OracleHolder](Holder.md)

Creates a new Oracle schema holder inside a database. If a schema holder is defined, no schema can be loaded in the main database.

### [MSSHolder](Holder.md)

Creates a new SQL Server schema holder inside a database. If a schema holder is defined, no schema can be loaded in the main database.

### [ODBCHolder](Holder.md)

Creates a new ODBC schema holder inside a database. If a schema holder is defined, no schema can be loaded in the main database.

## Examples
```xml
<PCTCreateBase dbName="MyDB" dlcHome="${env.DLC}" />
```
Creates an empty database named MyDB in current directory. Command line used is procopy empty8 MyDB

```xml
<PCTCreateBase dbName="MyDB" destDir="MyDir" dlcHome="${env.DLC}" schemaFile="/home/test/MySchema.df" wordRules="1">
  <sort>
    <fileset dir="foo" includes="*.df" />
    <reverse xmlns="antlib:org.apache.tools.ant.types.resources.comparators">
      <date />
    </reverse>
  </sort>
</PCTCreateBase>
```
Creates an empty database named !MyDB in MyDir subdir of the current directory, then load proword.1 word break table (`_proutil MyDB -C word-rules 1`), and then loads schema from /home/test/MySchema.df, followed by every .df file in directory `foo`, sorted by descending modification date.

```xml
<echo file="test.st">
  b test.b1 f 1024
  b test.b2 v 2048
  d "Schema Area":6,64 test.d1 f 1024
  d "Schema Area":6,64 test.d2 v 2048
</echo>
<PCTCreateBase dbName="test" dlcHome="${env.DLC}" structFile="test.st" codepage="utf" />
```
Creates a database structure from test.st file (`_proutil prostrct create test test.st`) and then `procopy $DLC/prolang/utf/empty8 test`.

```xml
<PCTCreateBase dbName="test" dlcHome="${env.DLC}">
  <OracleHolder dbName="ora1" oracleVersion="8" codepage="iso8859-1" collation="BASIC" schemaFile="oradump.df" />
</PCTCreateBase>
```
Creates a new empty database, containing a schema holder for an ora1 oracle database, using a specific codepage and collation table, and loads oradump.df into database. The .df file should be generated using `prodict/ora/_gendsql.p` program (prodict.pl package in $DLC), or using the not-developed-yet DFConvert task