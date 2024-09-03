# Get-FalconFoundryRepository
## SYNOPSIS
List available Falcon Foundry repositories
## DESCRIPTION
Requires 'App Logs: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|CheckTestData|Boolean|Include whether test data is present in the application repository||||||
## SYNTAX
```powershell
Get-FalconFoundryRepository [[-CheckTestData] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /loggingapi/combined/repos/v1
```
### falconpy
[ListReposV1](https://github.com/CrowdStrike/falconpy/wiki/foundry-logscale#ListReposV1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
