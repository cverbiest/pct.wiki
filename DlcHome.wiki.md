# DlcHome task • &lt;pct:dlc_home /&gt;

## Description

Defines the global location of Progress. When the value is set, you don't have to define dlcHome attribute anymore in the rest of the build.
This task also adds /.pct/ to the default excluded files.

## Parameters
| **Attribute**| **Description**| **Type**| **Requirement**| **Default value**|
|:-------------|:---------------|:--------|:---------------|:-----------------|
|value         |Progress installation directory|File     |Required        |No default value  |

## Parameters as nested elements
None

## Examples
```
<!-- Before <DlcHome /> is set, you have to specify a value for dlcHome attribute -->
<PCTRun procedure="test.p" dlcHome="/path/to/dlc" />
<!-- From then, you don't have to specify dlcHome attribute -->
<DlcHome value="/path/to/dlc" />
<PCTRun procedure="test.p" />
```