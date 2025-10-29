# Get-FalconDataProtectionLabel
## SYNOPSIS
Search for Falcon Data Protection sensitivity labels
## DESCRIPTION
Requires 'Data Protection: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Sensitivity label identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`deleted`<BR>`display_name`<BR>`external_id`<BR>`name`||||||
|Sort|String|Property and direction to sort results|||`created_at\|asc`<BR>`created_at\|desc`<BR>`deleted\|asc`<BR>`deleted\|desc`<BR>`display_name\|asc`<BR>`display_name\|desc`<BR>`name\|asc`<BR>`name\|desc`<BR>`updated_at\|asc`<BR>`updated_at\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]||||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconDataProtectionLabel [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconDataProtectionLabel -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /data-protection/entities/labels/v2
GET /data-protection/queries/labels/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_