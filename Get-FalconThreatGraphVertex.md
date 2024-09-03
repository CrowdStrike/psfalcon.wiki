# Get-FalconThreatGraphVertex
## SYNOPSIS
Retrieve detail about vertexes in the Falcon ThreatGraph
## DESCRIPTION
Requires 'Threatgraph: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Vertex identifier||||X|X|
|VertexType|String|Vertex type [default: 'any-vertex']|||`accessories`<BR>`accessory`<BR>`actor`<BR>`ad-computers`<BR>`ad-groups`<BR>`ad_computer`<BR>`ad_group`<BR>`adfs-applications`<BR>`adfs_application`<BR>`aggregate-indicators`<BR>`aggregate_indicator`<BR>`any-vertex`<BR>`azure-ad-users`<BR>`azure-applications`<BR>`azure_ad_user`<BR>`azure_application`<BR>`certificate`<BR>`certificates`<BR>`command-lines`<BR>`command_line`<BR>`containerized-apps`<BR>`containerized_app`<BR>`control-graphs`<BR>`control_graph`<BR>`customer`<BR>`customers`<BR>`detection`<BR>`detection-indices`<BR>`detection_index`<BR>`detections`<BR>`devices`<BR>`direct`<BR>`directs`<BR>`domain`<BR>`domains`<BR>`extracted-files`<BR>`extracted_file`<BR>`firewall`<BR>`firewall_rule_match`<BR>`firewall_rule_matches`<BR>`firewalls`<BR>`firmware`<BR>`firmwares`<BR>`host-names`<BR>`host_name`<BR>`hunting-leads`<BR>`hunting_lead`<BR>`idp-indicators`<BR>`idp-sessions`<BR>`idp_indicator`<BR>`idp_session`<BR>`incident`<BR>`incidents`<BR>`indicator`<BR>`indicators`<BR>`ipv4`<BR>`ipv6`<BR>`k8s_cluster`<BR>`k8s_clusters`<BR>`kerberos-tickets`<BR>`kerberos_ticket`<BR>`legacy-detections`<BR>`legacy_detection`<BR>`macro_script`<BR>`macro_scripts`<BR>`mobile-apps`<BR>`mobile-fs-volumes`<BR>`mobile-indicators`<BR>`mobile_app`<BR>`mobile_fs_volume`<BR>`mobile_indicator`<BR>`mobile_os_forensics_report`<BR>`mobile_os_forensics_reports`<BR>`module`<BR>`modules`<BR>`okta-applications`<BR>`okta-users`<BR>`okta_application`<BR>`okta_user`<BR>`ping-fed-applications`<BR>`ping_fed_application`<BR>`process`<BR>`processes`<BR>`quarantined-files`<BR>`quarantined_file`<BR>`script`<BR>`scripts`<BR>`sensor`<BR>`sensor-self-diagnostics`<BR>`sensor_self_diagnostic`<BR>`tag`<BR>`tags`<BR>`user-sessions`<BR>`user_id`<BR>`user_session`<BR>`users`<BR>`wifi-access-points`<BR>`wifi_access_point`<BR>`xdr`||X|
|Scope|String|Scope of the request|||`cspm`<BR>`customer`<BR>`cwpp`<BR>`device`<BR>`global`||X|
|Nano|Boolean|Return nano-precision entity timestamps||||||
|IncludeEdge|Switch|Include a brief list of connected edges||||||
## SYNTAX
```powershell
Get-FalconThreatGraphVertex [-Id] <String[]> [[-VertexType] <String>] [[-Scope] <String>] [[-Nano] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconThreatGraphVertex [-Id] <String[]> [[-VertexType] <String>] [[-Scope] <String>] [[-Nano] <Boolean>] -IncludeEdge [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /threatgraph/combined/{vertex-type}/summary/v1
GET /threatgraph/entities/{vertex-type}/v2
```
### falconpy
[entities_vertices_getv2](https://github.com/CrowdStrike/falconpy/wiki/threatgraph#entities_vertices_getv2)<BR>[combined_summary_get](https://github.com/CrowdStrike/falconpy/wiki/threatgraph#combined_summary_get)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
