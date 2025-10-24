# Get-FalconDataProtectionLocation
## SYNOPSIS
Search for Falcon Data Protection web locations
## DESCRIPTION
Requires 'Data Protection: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Web location identifier||||X|X|
|Type|String|The type of entity to query|||`custom`<BR>`predefined`|||
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`application_id`<BR>`deleted`<BR>`enterprise_account_id`<BR>`name`<BR>`provider_location_id`<BR>`type`||||||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconDataProtectionLocation [[-Type] <String>] [[-Filter] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconDataProtectionLocation -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /data-protection/entities/web-locations/v2
GET /data-protection/queries/web-locations/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_