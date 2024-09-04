# Get-FalconContainerCount
## SYNOPSIS
List resource counts from Falcon Cloud Security
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`agent_id`<BR>`agent_type`<BR>`allow_privilege_escalation`<BR>`cid`<BR>`cloud_account_id`<BR>`cloud_name`<BR>`cloud_region`<BR>`cluster_id`<BR>`cluster_name`<BR>`container_id`<BR>`container_name`<BR>`cve_id`<BR>`detection_name`<BR>`first_seen`<BR>`image_detection_count`<BR>`image_digest`<BR>`image_has_been_assessed`<BR>`image_id`<BR>`image_registry`<BR>`image_repository`<BR>`image_tag`<BR>`image_vulnerability_count`<BR>`insecure_mount_source`<BR>`insecure_mount_type`<BR>`insecure_propagation_mode`<BR>`interactive_mode`<BR>`ipv4`<BR>`ipv6`<BR>`labels`<BR>`last_seen`<BR>`namespace`<BR>`node_name`<BR>`node_uid`<BR>`package_name_version`<BR>`pod_id`<BR>`pod_name`<BR>`port`<BR>`privileged`<BR>`root_write_access`<BR>`run_as_root_group`<BR>`run_as_root_user`<BR>`running_status`||||||
|Resource|String|Falcon Cloud Security resource to count [default: containers]||||||
|Type|String|Retrieve specific counts by type [default: count]||||||
## SYNTAX
```powershell
Get-FalconContainerCount [[-Filter] <String>] [[-Resource] <String>] [[-Type] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/aggregates/{resource}/{type}/v1
```
## USAGE

_2024-09-03: PSFalcon v2.2.7_
