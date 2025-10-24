# Get-FalconDataProtectionPattern
## SYNOPSIS
Search for Falcon Data Protection content patterns
## DESCRIPTION
Requires 'Data Protection: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Content pattern identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`category`<BR>`created_at`<BR>`deleted`<BR>`example`<BR>`name`<BR>`region`<BR>`type`<BR>`updated_at`||||||
|Sort|String|Property and direction to sort results|||`category\|asc`<BR>`category\|desc`<BR>`created_at\|asc`<BR>`created_at\|desc`<BR>`deleted\|asc`<BR>`deleted\|desc`<BR>`example\|asc`<BR>`example\|desc`<BR>`name\|asc`<BR>`name\|desc`<BR>`region\|asc`<BR>`region\|desc`<BR>`type\|asc`<BR>`type\|desc`<BR>`updated_at\|asc`<BR>`updated_at\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconDataProtectionPattern [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconDataProtectionPattern -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /data-protection/entities/content-patterns/v1
GET /data-protection/queries/content-patterns/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_