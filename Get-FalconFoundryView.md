# Get-FalconFoundryView
## SYNOPSIS
List available Falcon Foundry views
## DESCRIPTION
Requires 'App Logs: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|CheckTestData|Boolean|Include whether test data is present in the application repository||||||
## SYNTAX
```powershell
Get-FalconFoundryView [[-CheckTestData] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /loggingapi/entities/views/v1
```
### falconpy
[ListViewV1](https://github.com/CrowdStrike/falconpy/wiki/foundry-logscale#ListViewV1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
