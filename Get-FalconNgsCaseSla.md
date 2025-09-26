# Get-FalconNgsCaseSla
## SYNOPSIS
Search for Falcon NGSIEM case SLAs
## DESCRIPTION
Requires 'Case Templates: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|SLA identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`created_by.username`<BR>`created_timestamp`<BR>`name`<BR>`updated_by.username`<BR>`updated_timestamp`||||||
|Limit|Int32|Maximum number of results per request||||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconNgsCaseSla [[-Filter] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconNgsCaseSla -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /casemgmt/entities/slas/v1
GET /casemgmt/queries/slas/v1
```
### falconpy
[queries_slas_get_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#queries_slas_get_v1)<BR>[entities_slas_get_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#entities_slas_get_v1)
## USAGE
### Search for SLAs
```powershell
Get-FalconNgsCaseSla -Filter "created_timestamp:>'2025-07-20'" -Limit 5
```
### Retrieve detailed information for SLA identifiers
```powershell
Get-FalconNgsCaseSla -Id <id>,<id>
```
_2025-09-26: PSFalcon v2.2.9_
