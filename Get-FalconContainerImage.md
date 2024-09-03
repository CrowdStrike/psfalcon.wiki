# Get-FalconContainerImage
## SYNOPSIS
Search for Falcon Cloud Security container images
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request||||||
|WithConfig|Boolean|Include container image configuration detail||||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconContainerImage [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconContainerImage [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-WithConfig] <Boolean> [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/combined/container-images/v1
GET /container-security/combined/images/detail/v1
```
### falconpy
[ReadRunningContainerImages](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#ReadRunningContainerImages)<BR>[CombinedImageDetail](https://github.com/CrowdStrike/falconpy/wiki/container-images#CombinedImageDetail)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
