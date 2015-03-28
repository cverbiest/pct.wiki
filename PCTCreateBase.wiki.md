# PCTCreateBase task -- `<pct:db_create />`

## Description

Creates Progress database.

## Parameters

| **Attribute**| **Description**| **Type**| **Requirement**| **Default value**|
|:-------------|:---------------|:--------|:---------------|:-----------------|
|dbName        |Database name   |String   |Required        |No default value  |
|destDir       |Destination directory where to create the database|File     |Optional        |Current directory |
|schemaFile    |Initial dump file(s) to load into database. Separate dump filenames with commas. Files are resolved first as an absolute path, then relative to base directory.|String   |Optional        |No default value  |
|structFile    |Structure description file|File     |Optional        |No default value  |
|blockSize     |Block size in kilobytes (1, 2, 4 or 8)|Integer  |Optional        |8                 |
|noInit        |No initialization of database schema (procopy emptyX dbName)|Boolean  |No              |False             |
|codepage      |Copy empty database from a prolang subdirectory. So database use a specific codepage instead of the undefined codepage|String   |No              |No default value (undefined)|
|wordRules     |Assign a specific word rules table to a database (ie runs a `proutil dbname -C word-rules XXX`). This command is run before loading schema (if available). This command is not run if parameter not defined.|Integer  |No              |No default value (undefined)|
|multiTenant   |Enable multitenancy for this database|Boolean  |Optional        |False             |
|failOnError   |Only during schema load|Boolean  |Optional        |True              |
|collation     |Load collation table (copy from `$DLC/prolang` or `$DLC/prolang/codepage`)|String   |Optional        |No default value  |
|cpInternal    |Internal code page|String   |Optional        |No default value  |
|newInstance   |Appends -newInstance in the procopy command line|Boolean  |Optional        |False             |
|largeFiles    |Enable large files for this database|Boolean  |Optional        |False             |
|relative      |Appends -relative in the procopy command line|Boolean  |Optional        |False             |
|auditing      |Enable auditing for this database|Boolean  |Optional        |False             |
|auditArea     |Audit tables area name|String   |Optional        |No default value  |
|auditIndexArea|Audit indexes area name|String   |Optional        |No default value  |

PCTCreateBase inherits attributes from [PCT](PCT.md).

## Parameters as nested elements

### [Resource Collection](http://ant.apache.org/manual/Types/resources.html#collection)

Adds a resource collection to be loaded in database

### [propath](http://ant.apache.org/manual/using.html#path)

Creates a nested propath, and adds it to the implicit propath. The propath is only used during schema update.

### [OracleHolder](Holder.md)

Creates a new Oracle schema holder inside a database. If a schema holder is defined, no schema can be loaded in the main database.

### [MSSHolder](Holder.md)

Creates a new SQL Server schema holder inside a database. If a schema holder is defined, no schema can be loaded in the main database.

### [ODBCHolder](Holder.md)

Creates a new ODBC schema holder inside a database. If a schema holder is defined, no schema can be loaded in the main database.

## Examples
```
<PCTCreateBase dbName="MyDB" dlcHome="${env.DLC}" />
```
Creates an empty database named MyDB in current directory. Command line used is procopy empty8 MyDB

```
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

```
<echo file="test.st">
  b test.b1 f 1024
  b test.b2 v 2048
  d "Schema Area":6,64 test.d1 f 1024
  d "Schema Area":6,64 test.d2 v 2048
</echo>
<PCTCreateBase dbName="test" dlcHome="${env.DLC}" structFile="test.st" codepage="utf" />
```
Creates a database structure from test.st file (`_proutil prostrct create test test.st`) and then `procopy $DLC/prolang/utf/empty8 test`.

```
<PCTCreateBase dbName="test" dlcHome="${env.DLC}">
  <OracleHolder dbName="ora1" oracleVersion="8" codepage="iso8859-1" collation="BASIC" schemaFile="oradump.df" />
</PCTCreateBase>
```
Creates a new empty database, containing a schema holder for an ora1 oracle database, using a specific codepage and collation table, and loads oradump.df into database. The .df file should be generated using `prodict/ora/_gendsql.p` program (prodict.pl package in $DLC), or using the not-developed-yet DFConvert task