## Description
Creates a sports2000 database

## XML namespace
`<pct:sports2000 />`

## Parameters

| **Attribute**| **Description**|
|:-------------|:---------------|
|_dbName_        |Database name   |
|destDir       |Destination directory where to create the database. Default value is current work directory.|

PCTCreateBase inherits attributes from [[PCT]].

## Parameters as nested elements

## Examples
```xml
<sports2000 dbName="sp2k" destDir="db" dlcHome="${DLC}" />
```
Creates a copy of sports2000 database named sp2k in `db` directory.