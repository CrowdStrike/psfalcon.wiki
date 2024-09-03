# Invoke-FalconFileVantageWorkflow
## SYNOPSIS
Execute an on-demand Falcon Fusion workflow for Falcon FileVantage changes
## DESCRIPTION
Requires 'Falcon FileVantage: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|FileVantage change identifier||||X|X|
## SYNTAX
```powershell
Invoke-FalconFileVantageWorkflow [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /filevantage/entities/workflow/v1
```
### falconpy
[signalChangesExternal](https://github.com/CrowdStrike/falconpy/wiki/filevantage#signalChangesExternal)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
