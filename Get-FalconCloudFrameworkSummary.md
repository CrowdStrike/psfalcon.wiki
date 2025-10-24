# Get-FalconCloudFrameworkSummary
## SYNOPSIS
Retrieve Falcon Cloud Security compliance framework summaries
## DESCRIPTION
Requires 'Cloud Security API Assets: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`account_id`<BR>`account_name`<BR>`business_impact`<BR>`cloud_group`<BR>`cloud_label`<BR>`cloud_label_id`<BR>`cloud_provider`<BR>`cloud_scope`<BR>`environment`<BR>`region`<BR>`resource_type`<BR>`tag_key`<BR>`tag_value`||||||
|Id|String[]|Compliance framework identifier||||X|X|
## SYNTAX
```powershell
Get-FalconCloudFrameworkSummary [[-Filter] <String>] [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cloud-security-compliance/entities/framework-posture-summaries/v1
```
### falconpy
[cloud_compliance_framework_posture_summaries](https://github.com/CrowdStrike/falconpy/wiki/cloud-security-compliance#cloud_compliance_framework_posture_summaries)
## USAGE

_2025-10-24: PSFalcon v2.3.0_