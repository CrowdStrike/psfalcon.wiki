# Get-FalconContainerAssessment
## SYNOPSIS
Search for Falcon Container Security image assessment results
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`container_id`<BR>`container_running_status`<BR>`cve_id`<BR>`detection_name`<BR>`detection_severity`<BR>`first_seen`<BR>`image_digest`<BR>`image_id`<BR>`registry`<BR>`repository`<BR>`tag`<BR>`vulnerability_severity`||||||
|Sort|String|Property and direction to sort results|||`first_seen.asc`<BR>`first_seen.desc`<BR>`highest_detection_severity.asc`<BR>`highest_detection_severity.desc`<BR>`highest_vulnerability_severity.asc`<BR>`highest_vulnerability_severity.desc`<BR>`image_digest.asc`<BR>`image_digest.desc`<BR>`image_id.asc`<BR>`image_id.desc`<BR>`registry.asc`<BR>`registry.desc`<BR>`repository.asc`<BR>`repository.desc`<BR>`tag.asc`<BR>`tag.desc`|||
|Limit|Int32|Maximum number of results per request|`1`|`100`||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconContainerAssessment [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/combined/image-assessment/images/v1
```
### falconpy
[GetCombinedImages](https://github.com/CrowdStrike/falconpy/wiki/container-images#GetCombinedImages)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
