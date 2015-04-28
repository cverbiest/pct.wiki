## Description

This is the super (and abstract) class for creating tasks involving PCT.

## Parameters

| Attribute | Description |
|---|---|---|
|dlcHome (‡)|OpenEdge installation directory|
‡ Mandatory attribute

If [[DlcHome]] task is used, the dlcHome attribute doesn't have to be specified in every task.

## Parameters as nested elements
None

## Examples
### Example 1
```xml
<DlcHome value="/path/to/dlc" />
```
Will use `/path/to/dlc` in any subsequent PCT task.
### Example 2
```xml
<DlcHome value="${DLC}" />
```
Will use the content of the DLC variable in any subsequent PCT task. This DLC variable is usually passed from the command line :
```
ant -DDLC=/path/to/dlc targetName
```
### Example 3
```xml
<property environment="env"/>
<DlcHome value=${env.DLC}" />
```
Will use the content of the DLC environment variable in any subsequent PCT task.