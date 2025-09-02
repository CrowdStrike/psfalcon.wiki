# Get-FalconNgsSavedQuery
## SYNOPSIS
Search for Falcon NGSIEM saved queries
## DESCRIPTION
Requires 'NGSIEM Saved Queries: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Saved query identifier|||||X|
|Domain|String|Repository or view|||`all`<BR>`dashboards`<BR>`falcon`<BR>`third-party`||X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Limit|String|Maximum number of results per request [default: 50]||||||
|Offset|String|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconNgsSavedQuery [-Domain] <String> [[-Filter] <String>] [[-Limit] <String>] [-Offset <String>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconNgsSavedQuery [-Id] <String> [-Domain] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /ngsiem-content/entities/savedqueries-template/v1
GET /ngsiem-content/queries/savedqueries/v1
```
### falconpy
[ListSavedQueries](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#ListSavedQueries)<BR>[GetSavedQueryTemplate](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#GetSavedQueryTemplate)
## USAGE

_2025-09-02: PSFalcon v2.2.9_