# Get-FalconContainerAlert
## SYNOPSIS
Search for Falcon Container Security container alerts
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`cid`<BR>`container_id`<BR>`last_seen`<BR>`name`<BR>`severity`||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request||||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconContainerAlert [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/combined/container-alerts/v1
```
### falconpy
[SearchAndReadContainerAlerts](https://github.com/CrowdStrike/falconpy/wiki/container-alerts#SearchAndReadContainerAlerts)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
