# PCTConnection / DBConnection type

## XML namespace

`<pct:dbConnection />` or `<pct:db_connection />`

## Description

Adds a database connection. Both PCTConnection and DBConnection can be used.

## Parameters

| **Attribute**| **Description**| **Type**| **Requirement**| **Default value**|
|:-------------|:---------------|:--------|:---------------|:-----------------|
|dbName        |Database physical name|String   |At least one of these is required.|No default value  |
|paramFile     |Parameter file (-pf parameter). If paramFile is set and dbName is unset, paramFile is always in first position. If both paramFile and dbName are set, dbName is in first position and paramFile in second position. Don't define multiple database connections in a single paramFile, this can lead to unexpected behavior.|File     |No default value|
|dbDir         |Directory where database is physically located (relative to baseDir)|File     |Optional        |No default value  |
|dbPort        |TCP port to connect to (-S parameter)|String   |Optional        |No default value  |
|protocol      |Protocol to use (-N parameter)|String   |No              |No default value  |
|logicalName   |Logical name for the database (-ld parameter)|String   |No              |No default value  |
|cacheFile     |Name of the binary cache file (-cache parameter)|File     |No              |No default value  |
|dataService   |Dataservice (-DataService parameter)|String   |No              |No default value  |
|dbType        |Database type (Oracle, SQL Server, ...) (-dt parameter)|String   |No              |No default value  |
|hostName      |Host name where the database resides (-H parameter)|String   |No              |No default value  |
|userName      |Login (-U parameter)|String   |No              |No default value  |
|password      |Password (-P parameter)|String   |No              |No default value  |
|readOnly      |Open the database in read-only mode (-RO parameter)|Boolean  |No              |No                |
|singleUser    |Open the database in single-user mode (-1 parameter)|Boolean  |No              |No                |

## Parameters as nested elements

### [Alias](PCTAlias.md) (or [PCTAlias](PCTAlias.md))

Adds an alias to a connection

## References

As of build #165, it is possible to define database connection references. When accessing references, you can only add aliases ; for example, you can't override dbName of the referenced object.

## Examples
```
<PCTRun ...>
  <PCTConnection dbName="foo" logicalName="bar" paramFile="conf/param.pf"/>
  <!-- DBConnection type is identical to PCTConnection -->
  <DBConnection dbName="db2" dbDir="." />
</PCTRun>
```
On the command line will be appended the following parameters : `-db foo -pf conf/param.pf -ld bar`

```
<project>
  <!-- Define a first connection -->
  <DBConnection id="db1" dbName="foo" hostname="localhost" dbPort="10000" />
  <!-- Define a second connection with one alias -->
  <DBConnection id="db2" dbName="bar" dbDir="/var/db" singleUser="true">
    <Alias name="db3" />
  </DBConnection>

  <target name="build">
    <!-- Execute with only one database connected -->
    <PCTRun procedure="...">
      <DBConnection refid="db1" />
    </PCTRun>
    <PCTCompile destDir="build">
      <!-- Use first referenced connection, and add one alias -->
      <DBConnection refid="db1">
        <Alias name="db4" />
      </DBConnection>
      <!-- Second connection, alias db3 remains defined -->
      <DBConnection refid="db2" />
    </PCTCompile>
  </target>
</project>
```