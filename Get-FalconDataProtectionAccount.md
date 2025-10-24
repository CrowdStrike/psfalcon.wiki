# Get-FalconDataProtectionAccount
## SYNOPSIS
Search for Falcon Data Protection enterprise accounts
## DESCRIPTION
Requires 'Data Protection: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Enterprise account identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`application_group_id`<BR>`created_at`<BR>`deleted`<BR>`name`<BR>`updated_at`||||||
|Sort|String|Property and direction to sort results|||`application_group_id\|asc`<BR>`application_group_id\|desc`<BR>`created_at\|asc`<BR>`created_at\|desc`<BR>`deleted\|asc`<BR>`deleted\|desc`<BR>`name\|asc`<BR>`name\|desc`<BR>`updated_at\|asc`<BR>`updated_at\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconDataProtectionAccount [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconDataProtectionAccount -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /data-protection/entities/enterprise-accounts/v1
GET /data-protection/queries/enterprise-accounts/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_