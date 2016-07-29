## Description

Load binary datas into database.

## XML namespace

```<pct:binary_load />```

## Parameters

| **Attribute**| **Description**|**Default value**|
|:-------------|:---------------|:---------------:|
|rebuildIndexes|Yes if indexes should be rebuild (build indexes option)|Yes               |
|IndexRebuildTimeout|Timeout before rebuilding indexes (-G option)|0                 |
† Only one of those attributes is mandatory ‡ Mandatory attribute

PCTBinaryLoad inherits attributes from [[PCT]].

## Parameters as nested elements

### [[DBConnection]]

One and only one connection should be used with this task.

### fileset

Adds a file set to the file list to load

## Examples

None