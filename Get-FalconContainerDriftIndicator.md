# Get-FalconContainerDriftIndicator
## SYNOPSIS
Search for Falcon Container Security container drift indicators
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Falcon Cloud Security drift indicator||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request||||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconContainerDriftIndicator [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconContainerDriftIndicator -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconContainerDriftIndicator [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] -Detailed [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/combined/drift-indicators/v1
GET /container-security/entities/drift-indicators/v1
GET /container-security/queries/drift-indicators/v1
```
### falconpy
[SearchDriftIndicators](https://github.com/CrowdStrike/falconpy/wiki/drift-indicators#SearchDriftIndicators)<BR>[ReadDriftIndicatorEntities](https://github.com/CrowdStrike/falconpy/wiki/drift-indicators#ReadDriftIndicatorEntities)<BR>[SearchAndReadDriftIndicatorEntities](https://github.com/CrowdStrike/falconpy/wiki/drift-indicators#SearchAndReadDriftIndicatorEntities)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
