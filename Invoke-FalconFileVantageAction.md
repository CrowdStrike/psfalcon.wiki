# Invoke-FalconFileVantageAction
## SYNOPSIS
Perform actions on Falcon FileVantage changes
## DESCRIPTION
Requires 'Falcon FileVantage: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Action to perform|||`suppress`<BR>`unsuppress`<BR>`purge`|||
|Comment|String|Audit log comment||||||
|Id|String[]|FileVantage change identifier||||X|X|
## SYNTAX
```powershell
Invoke-FalconFileVantageAction [-Name] <String> [[-Comment] <String>] [[-Id] <String[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /filevantage/entities/actions/v1
```
### falconpy
[startActions](https://github.com/CrowdStrike/falconpy/wiki/filevantage#startActions)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
