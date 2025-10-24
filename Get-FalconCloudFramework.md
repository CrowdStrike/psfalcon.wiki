# Get-FalconCloudFramework
## SYNOPSIS
Search for Falcon Cloud Security compliance frameworks
## DESCRIPTION
Requires 'Cloud Security Policies: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Compliance framework identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`compliance_framework_authority`<BR>`compliance_framework_name`<BR>`compliance_framework_version`||||||
|Sort|String|Property and direction to sort results|||`compliance_framework_authority\|asc`<BR>`compliance_framework_authority\|desc`<BR>`compliance_framework_name\|asc`<BR>`compliance_framework_name\|desc`<BR>`compliance_framework_version\|asc`<BR>`compliance_framework_version\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconCloudFramework [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconCloudFramework -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cloud-policies/entities/compliance/frameworks/v1
GET /cloud-policies/queries/compliance/frameworks/v1
```
### falconpy
[QueryComplianceFrameworks](https://github.com/CrowdStrike/falconpy/wiki/cloud-policies#QueryComplianceFrameworks)<BR>[GetComplianceFrameworks](https://github.com/CrowdStrike/falconpy/wiki/cloud-policies#GetComplianceFrameworks)
## USAGE

_2025-10-24: PSFalcon v2.3.0_