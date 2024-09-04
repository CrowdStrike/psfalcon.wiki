# Get-FalconContainerDetection
## SYNOPSIS
Search for Falcon Cloud Security image assessment detections
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`cid`<BR>`container_id`<BR>`detection_type`<BR>`id`<BR>`image_digest`<BR>`image_id`<BR>`image_registry`<BR>`image_repository`<BR>`image_tag`<BR>`name`<BR>`severity`||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request|`1`|`100`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconContainerDetection [[-Filter] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconContainerDetection [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/combined/detections/v1
GET /container-security/queries/detections/v1
```
### falconpy
[SearchDetections](https://github.com/CrowdStrike/falconpy/wiki/container-detections#SearchDetections)<BR>[ReadCombinedDetections](https://github.com/CrowdStrike/falconpy/wiki/container-detections#ReadCombinedDetections)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
