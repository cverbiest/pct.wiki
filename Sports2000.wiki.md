# Sports2000 task -- `<pct:sports2000 />`

## Description

Creates a sports2000 database

## Parameters

| **Attribute**| **Description**| **Type**| **Requirement**| **Default value**|
|:-------------|:---------------|:--------|:---------------|:-----------------|
|dbName        |Database name   |String   |Required        |No default value  |
|destDir       |Destination directory where to create the database|File     |Optional        |Current directory |

PCTCreateBase inherits attributes from [PCT](PCT.md).

## Parameters as nested elements

## Examples
```
<sports2000 dbName="sp2k" destDir="db" dlcHome="${DLC}" />
```
Creates a copy of sports2000 database named sp2k in `db` directory.