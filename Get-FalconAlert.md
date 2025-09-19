# Get-FalconAlert
## SYNOPSIS
Search for alerts
## DESCRIPTION
Requires 'Alerts: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Alert identifier||||X|X|
|IncludeHidden|Boolean|Include hidden alerts when retrieving results by identifier||||||
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Query|String|Perform a generic substring search across available fields||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request|`1`|`10000`||||
|Offset|Int32|Position to begin retrieving results||||||
|After|String|Pagination token to retrieve the next set of results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconAlert [[-Filter] <String>] [[-Query] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAlert -Id <String[]> [[-IncludeHidden] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAlert [-Filter] <String> [[-Sort] <String>] [[-Limit] <Int32>] [-After <String>] -Detailed [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /alerts/queries/alerts/v2
POST /alerts/combined/alerts/v1
POST /alerts/entities/alerts/v2
```
### falconpy
[GetQueriesAlertsV2](https://github.com/CrowdStrike/falconpy/wiki/alerts#GetQueriesAlertsV2)<BR>[PostEntitiesAlertsV2](https://github.com/CrowdStrike/falconpy/wiki/alerts#PostEntitiesAlertsV2)<BR>[PostCombinedAlertsV1](https://github.com/CrowdStrike/falconpy/wiki/alerts#PostCombinedAlertsV1)
## USAGE
### Find identity alerts
```powershell
Get-FalconAlert -Filter "data_domains:'Identity'" [-Detailed] [-All]
```
### Find endpoint alerts
```powershell
Get-FalconAlert -Filter "data_domains:'Endpoint'" [-Detailed] [-All]
```
### Find alerts assigned to a user
```powershell
Get-FalconAlert -Filter "assigned_to_name:'Example Username'" [-Detailed] [-All]
```

_2025-09-19: PSFalcon v2.2.9_