# Get-FalconNgsDataConnection
## SYNOPSIS
Search for configured Falcon NGSIEM data connections or retrieve their status
## DESCRIPTION
Requires 'NGSIEM Data Connections API: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Data connection identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Status|Switch|Limit results to provisioning status for provided data connection identifier||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconNgsDataConnection [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconNgsDataConnection -Id <String[]> -Status [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconNgsDataConnection -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /ngsiem/combined/connections/v1
GET /ngsiem/entities/connections/status/v1
GET /ngsiem/entities/connections/v1
```
## USAGE

_2025-12-23: PSFalcon v2.3.0_