# Get-FalconCloudControl
## SYNOPSIS
Search for Falcon Cloud Security compliance controls
## DESCRIPTION
Requires 'Cloud Security Policies: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Compliance control identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`compliance_control_authority`<BR>`compliance_control_benchmark_name`<BR>`compliance_control_benchmark_version`<BR>`compliance_control_name`<BR>`compliance_control_requirement`<BR>`compliance_control_section`<BR>`compliance_control_type`||||||
|Sort|String|Property and direction to sort results|||`compliance_control_authority\|asc`<BR>`compliance_control_authority\|desc`<BR>`compliance_control_benchmark_name\|asc`<BR>`compliance_control_benchmark_name\|desc`<BR>`compliance_control_benchmark_version\|asc`<BR>`compliance_control_benchmark_version\|desc`<BR>`compliance_control_name\|asc`<BR>`compliance_control_name\|desc`<BR>`compliance_control_requirement\|asc`<BR>`compliance_control_requirement\|desc`<BR>`compliance_control_section\|asc`<BR>`compliance_control_section\|desc`<BR>`compliance_control_type\|asc`<BR>`compliance_control_type\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconCloudControl [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconCloudControl -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cloud-policies/entities/compliance/controls/v1
GET /cloud-policies/queries/compliance/controls/v1
```
### falconpy
[QueryComplianceControls](https://github.com/CrowdStrike/falconpy/wiki/cloud-policies#QueryComplianceControls)<BR>[GetComplianceControls](https://github.com/CrowdStrike/falconpy/wiki/cloud-policies#GetComplianceControls)
## USAGE

_2025-10-24: PSFalcon v2.3.0_