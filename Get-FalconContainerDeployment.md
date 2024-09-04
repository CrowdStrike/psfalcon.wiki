# Get-FalconContainerDeployment
## SYNOPSIS
Search for Falcon Cloud Security Kubernetes deployments
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`annotations_list`<BR>`cid`<BR>`cloud_account_id`<BR>`cloud_name`<BR>`cloud_region`<BR>`cluster_id`<BR>`cluster_name`<BR>`deployment_id`<BR>`deployment_name`<BR>`first_seen`<BR>`last_seen`<BR>`namespace`<BR>`pod_count`<BR>`resource_status`||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request||||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconContainerDeployment [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/combined/deployments/v1
```
### falconpy
[ReadDeploymentCombined](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#ReadDeploymentCombined)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
