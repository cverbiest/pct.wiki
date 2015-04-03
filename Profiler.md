# Profiler type

## Description

Defines profiler options

## Parameters

| **Attribute**| **Description**| **Type**| **Requirement**| **Default value**|
|:-------------|:---------------|:--------|:---------------|:-----------------|
|enabled       |Enables or disables profiler|Boolean  |Required        |False             |
|description   |Description of profiler session|String   |Optional        |Default description|
|outputDir     |Generates a profiler output in this directory, with a unique name|File     |Either outputDir or outputFile must be defined|No default value  |
|outputFile    |Profiler output file name|File     |Either outputDir or outpuFile must be defined|No default value  |
|coverage      |Enables code coverage|Boolean  |Optional        |False             |
|statistics    |Enables statistics|Boolean  |Optional        |False             |
|listings      |Generates debug listing files in this directory|File     |Optional        |No default value  |

## Parameters as nested elements

None

## Examples
```
<PCTRun ...>
  <Profiler enabled="true" outputDir="profiler" coverage="true" />
</PCTRun>
```
Executes this session with profiler, generating a unique file name in profiler directory (called for example profiler123456.out), with code coverage activated.