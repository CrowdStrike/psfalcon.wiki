# Get-FalconDataProtectionType
## SYNOPSIS
Search for Falcon Data Protection file types
## DESCRIPTION
Requires 'Data Protection: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|File type identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`created_at`<BR>`name`<BR>`updated_at`||||||
|Sort|String|Property and direction to sort results|||`created_at\|asc`<BR>`created_at\|desc`<BR>`name\|asc`<BR>`name\|desc`<BR>`updated_at\|asc`<BR>`updated_at\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconDataProtectionType [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconDataProtectionType -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /data-protection/entities/file-types/v1
GET /data-protection/queries/file-types/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_