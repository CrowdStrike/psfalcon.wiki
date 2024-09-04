# Get-FalconContainerPod
## SYNOPSIS
Search for Falcon Cloud Security Kubernetes pods
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`agent_id`<BR>`agent_type`<BR>`allow_privilege_escalation`<BR>`annotations_list`<BR>`cid`<BR>`cloud_account_id`<BR>`cloud_name`<BR>`cloud_region`<BR>`cluster_id`<BR>`cluster_name`<BR>`container_count`<BR>`ipv4`<BR>`ipv6`<BR>`labels`<BR>`last_seen`<BR>`namespace`<BR>`node_name`<BR>`node_uid`<BR>`owner_id`<BR>`owner_type`<BR>`pod_external_id`<BR>`pod_id`<BR>`pod_name`<BR>`port`<BR>`privileged`<BR>`resource_status`<BR>`root_write_access`<BR>`run_as_root_group`<BR>`run_as_root_user`||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request||||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconContainerPod [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/combined/pods/v1
```
### falconpy
[ReadPodCombined](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#ReadPodCombined)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
