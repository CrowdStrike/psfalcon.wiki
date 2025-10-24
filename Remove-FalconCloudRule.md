# Remove-FalconCloudRule
## SYNOPSIS
Remove Falcon Cloud Security compliance rules
## DESCRIPTION
Requires 'Cloud Security Policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Compliance rule identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconCloudRule [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /cloud-policies/entities/rules/v1
```
### falconpy
[DeleteRuleMixin0](https://github.com/CrowdStrike/falconpy/wiki/cloud-policies#DeleteRuleMixin0)
## USAGE

_2025-10-24: PSFalcon v2.3.0_