# Remove-FalconItHostGroup
## SYNOPSIS
Remove host groups from Falcon for IT policies
## DESCRIPTION
Requires 'IT Automation - Policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|PolicyId|String|Policy identifier||||||
|Id|String[]|Host group identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconItHostGroup [-PolicyId] <String> [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /it-automation/entities/policies-host-groups/v1
```
### falconpy
[ITAutomationUpdatePolicyHostGroups](https://github.com/CrowdStrike/falconpy/wiki/host-group#ITAutomationUpdatePolicyHostGroups)
## USAGE
### Remove host groups from a policy
```powershell
Remove-FalconItHostGroup -PolicyId <id> -Id <id>,<id>
```
_2025-09-22: PSFalcon v2.2.9_