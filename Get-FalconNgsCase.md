# Get-FalconNgsCase
## SYNOPSIS
Search for Falcon NGSIEM cases
## DESCRIPTION
Requires 'Cases: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Case identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Query|String|Perform a generic substring search across available fields||||||
|Sort|String|Property and direction to sort results|||`assigned_to_name\|asc`<BR>`assigned_to_name\|desc`<BR>`assigned_to_userid\|asc`<BR>`assigned_to_userid\|desc`<BR>`assigned_to_uuid\|asc`<BR>`assigned_to_uuid\|desc`<BR>`cid\|asc`<BR>`cid\|desc`<BR>`created_timestamp\|asc`<BR>`created_timestamp\|desc`<BR>`status\|asc`<BR>`status\|desc`<BR>`tags\|asc`<BR>`tags\|desc`<BR>`updated_timestamp\|asc`<BR>`updated_timestamp\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`10000`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconNgsCase [[-Filter] <String>] [[-Query] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconNgsCase -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cases/queries/cases/v1
POST /cases/entities/cases/v2
```
### falconpy
[queries_cases_get_v1](https://github.com/CrowdStrike/falconpy/wiki/cases#queries_cases_get_v1)<BR>[entities_cases_post_v2](https://github.com/CrowdStrike/falconpy/wiki/cases#entities_cases_post_v2)
## USAGE
### Search for case identifiers
```powershell
Get-FalconNgsCase -Filter "name:'P1: Unauthorized Access'"
```
_2025-09-22: PSFalcon v2.2.9_
