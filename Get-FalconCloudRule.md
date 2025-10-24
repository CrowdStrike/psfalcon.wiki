# Get-FalconCloudRule
## SYNOPSIS
Search for Falcon Cloud Security compliance rules
## DESCRIPTION
Requires 'Cloud Security Policies: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Compliance rule identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`rule_auto_remediable`<BR>`rule_compliance_benchmark`<BR>`rule_compliance_framework`<BR>`rule_control_requirement`<BR>`rule_control_section`<BR>`rule_created_at`<BR>`rule_description`<BR>`rule_domain`<BR>`rule_mitre_tactic`<BR>`rule_mitre_technique`<BR>`rule_name`<BR>`rule_origin`<BR>`rule_parent_uuid`<BR>`rule_provider`<BR>`rule_resource_type`<BR>`rule_service`<BR>`rule_severity`<BR>`rule_short_code`<BR>`rule_status`<BR>`rule_subdomain`<BR>`rule_updated_at`<BR>`rule_updated_by`||||||
|Sort|String|Property and direction to sort results|||`rule_auto_remediable\|asc`<BR>`rule_auto_remediable\|desc`<BR>`rule_compliance_benchmark\|asc`<BR>`rule_compliance_benchmark\|desc`<BR>`rule_compliance_framework\|asc`<BR>`rule_compliance_framework\|desc`<BR>`rule_control_requirement\|asc`<BR>`rule_control_requirement\|desc`<BR>`rule_control_section\|asc`<BR>`rule_control_section\|desc`<BR>`rule_created_at\|asc`<BR>`rule_created_at\|desc`<BR>`rule_description\|asc`<BR>`rule_description\|desc`<BR>`rule_domain\|asc`<BR>`rule_domain\|desc`<BR>`rule_mitre_tactic\|asc`<BR>`rule_mitre_tactic\|desc`<BR>`rule_mitre_technique\|asc`<BR>`rule_mitre_technique\|desc`<BR>`rule_name\|asc`<BR>`rule_name\|desc`<BR>`rule_origin\|asc`<BR>`rule_origin\|desc`<BR>`rule_parent_uuid\|asc`<BR>`rule_parent_uuid\|desc`<BR>`rule_provider\|asc`<BR>`rule_provider\|desc`<BR>`rule_resource_type\|asc`<BR>`rule_resource_type\|desc`<BR>`rule_service\|asc`<BR>`rule_service\|desc`<BR>`rule_severity\|asc`<BR>`rule_severity\|desc`<BR>`rule_short_code\|asc`<BR>`rule_short_code\|desc`<BR>`rule_status\|asc`<BR>`rule_status\|desc`<BR>`rule_subdomain\|asc`<BR>`rule_subdomain\|desc`<BR>`rule_updated_at\|asc`<BR>`rule_updated_at\|desc`<BR>`rule_updated_by\|asc`<BR>`rule_updated_by\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconCloudRule [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconCloudRule -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cloud-policies/entities/rules/v1
GET /cloud-policies/queries/rules/v1
```
### falconpy
[QueryRule](https://github.com/CrowdStrike/falconpy/wiki/cloud-policies#QueryRule)<BR>[GetRule](https://github.com/CrowdStrike/falconpy/wiki/cloud-policies#GetRule)
## USAGE

_2025-10-24: PSFalcon v2.3.0_