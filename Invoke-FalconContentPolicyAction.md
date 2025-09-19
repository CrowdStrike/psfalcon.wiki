# Invoke-FalconContentPolicyAction
## SYNOPSIS
Perform actions on Content Update policies
## DESCRIPTION
Requires 'Content Update Policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Action to perform|||`add-host-group`<BR>`disable`<BR>`enable`<BR>`override-allow`<BR>`override-pause`<BR>`override-revert`<BR>`remove-host-group`<BR>`remove-pinned-content-version`<BR>`set-pinned-content-version`|||
|GroupId|String|Host group identifier||||||
|Id|String[]|Policy identifier||||X|X|
## SYNTAX
```powershell
Invoke-FalconContentPolicyAction [-Name] <String> [[-GroupId] <String>] [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /policy/entities/content-update-actions/v1
```
### falconpy
[performContentUpdatePoliciesAction](https://github.com/CrowdStrike/falconpy/wiki/policy#performContentUpdatePoliciesAction)
## USAGE

_2025-09-19: PSFalcon v2.2.9_