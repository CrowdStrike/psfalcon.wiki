# Get-FalconDataProtectionApplication
## SYNOPSIS
Search for Falcon Data Protection cloud applications
## DESCRIPTION
Requires 'Data Protection: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Cloud application identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`application_group_id`<BR>`deleted`<BR>`name`<BR>`supports_network_inspection`<BR>`type`||||||
|Sort|String|Property and direction to sort results|||`application_group_id\|asc`<BR>`application_group_id\|desc`<BR>`deleted\|asc`<BR>`deleted\|desc`<BR>`name\|asc`<BR>`name\|desc`<BR>`type\|asc`<BR>`type\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconDataProtectionApplication [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconDataProtectionApplication -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /data-protection/entities/cloud-applications/v1
GET /data-protection/queries/cloud-applications/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_