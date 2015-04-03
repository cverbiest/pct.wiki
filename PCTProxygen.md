# PCTProxygen task -- `<pct:proxygen />`

## Description

Generate proxies based on PXG files

## Parameters

| **Attribute**| **Description**| **Type**| **Requirement**| **Default value**|
|:-------------|:---------------|:--------|:---------------|:-----------------|
|srcFile       |PXG or XPXG file to use|File     |Required        |No default value  |
|keepFiles     |Leave proxy files|Boolean  |Optional        |No                |
|workingDirectory|Working directory|File     |Optional        |Current directory |

## Parameters as nested elements

### [jvmarg](http://ant.apache.org/manual/using.html#arg)

Use nested `<jvmarg>` elements to specify arguments for the forked VM.

## Examples

None