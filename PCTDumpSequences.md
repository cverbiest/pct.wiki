# PCTDumpSequences task -- `<pct:sequences_dump />`

## Description

Dumps sequences from a database to a directory

## Parameters

| **Attribute**| **Description**| **Type**| **Requirement**| **Default value**|
|:-------------|:---------------|:--------|:---------------|:-----------------|
|destDir       |Destination directory where to dump sequences (file name is always `_seqvals.d`)|File     |Required        ||No default value|
|Encoding      |Set encoding to be used to dump data.|String   |Optional        |If undefined or empty, -cpstream will be used|

PCTDumpSequences inherits attributes from [PCT](PCT.md) and [PCTRun](PCTRun.md). However, PCTDumpSequences must have one and only one PCTConnection.

## Parameters as nested elements

None

## Examples

```
<PCTDumpSequences destDir="datas" dlcHome="${env.DLC}">
  <PCTConnection dbName="test" singleUser="true" />
</PCTDumpSequences>
```
Connects in single-user mode to test.db and dumps sequences current value into datas directory