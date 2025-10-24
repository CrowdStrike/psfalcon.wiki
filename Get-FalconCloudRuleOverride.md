# Get-FalconCloudRuleOverride
## SYNOPSIS
Retrieve detail about Falcon Cloud Security compliance rule overrides
## DESCRIPTION
Requires 'Cloud Security Policies: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Compliance rule override identifier||||X|X|
## SYNTAX
```powershell
Get-FalconCloudRuleOverride [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cloud-policies/entities/rule-overrides/v1
```
### falconpy
[GetRuleOverride](https://github.com/CrowdStrike/falconpy/wiki/cloud-policies#GetRuleOverride)
## USAGE

_2025-10-24: PSFalcon v2.3.0_