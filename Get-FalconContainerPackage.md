# Get-FalconContainerPackage
## SYNOPSIS
Search for Falcon Cloud Security container packages
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`cid`<BR>`container_id`<BR>`cveid`<BR>`fix_status`<BR>`image_digest`<BR>`license`<BR>`package_name_version`<BR>`severity`<BR>`type`<BR>`vulnerability_count`||||||
|Sort|String|Property and direction to sort results|||`license.asc`<BR>`license.desc`<BR>`package_name_version.asc`<BR>`package_name_version.desc`<BR>`type.asc`<BR>`type.desc`|||
|Limit|Int32|Maximum number of results per request||||||
|OnlyZeroDayAffected|Boolean|Only return packages with zero days [default: false]||||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconContainerPackage [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [[-OnlyZeroDayAffected] <Boolean>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/combined/packages/v1
```
### falconpy
[ReadPackagesCombined](https://github.com/CrowdStrike/falconpy/wiki/container-packages#ReadPackagesCombined)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
