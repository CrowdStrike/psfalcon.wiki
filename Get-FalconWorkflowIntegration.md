# Get-FalconWorkflowIntegration
## SYNOPSIS
Search for Falcon Fusion workflow integrations
## DESCRIPTION
Requires 'API integrations: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
## SYNTAX
```powershell
Get-FalconWorkflowIntegration [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /plugins/combined/configs/v1
```
### falconpy
[GetCombinedPluginConfigs](https://github.com/CrowdStrike/falconpy/wiki/api-integrations#GetCombinedPluginConfigs)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
