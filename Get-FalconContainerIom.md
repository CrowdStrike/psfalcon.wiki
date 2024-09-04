# Get-FalconContainerIom
## SYNOPSIS
Search for Falcon Container Security Kubernetes Indicators of Misconfiguration
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Falcon Cloud Security Kubernetes IOM identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`cid`<BR>`cis_id`<BR>`cluster_id`<BR>`cluster_name`<BR>`containers_impacted_count`<BR>`containers_impacted_ids`<BR>`detection_type`<BR>`name`<BR>`namespace`<BR>`prevented`<BR>`resource_id`<BR>`resource_name`<BR>`resource_type`<BR>`severity`||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request||||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconContainerIom [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconContainerIom -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconContainerIom [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] -Detailed [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/combined/kubernetes-ioms/v1
GET /container-security/entities/kubernetes-ioms/v1
GET /container-security/queries/kubernetes-ioms/v1
```
### falconpy
[SearchKubernetesIoms](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#SearchKubernetesIoms)<BR>[ReadKubernetesIomEntities](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#ReadKubernetesIomEntities)<BR>[SearchAndReadKubernetesIomEntities](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#SearchAndReadKubernetesIomEntities)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
