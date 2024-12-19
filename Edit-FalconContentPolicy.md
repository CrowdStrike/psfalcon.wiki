# Edit-FalconContentPolicy
## SYNOPSIS
Modify Content Update policies
## DESCRIPTION
Requires 'Content Update Policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|InputObject|Object[]|||||X||
|Id|String|Policy identifier||||||
|Name|String|Policy name||||||
|Description|String|The new description to assign to the policy||||||
|Setting|Object|Policy settings||||||
## SYNTAX
```powershell
Edit-FalconContentPolicy [-Id] <String> [[-Name] <String>] [[-Description] <String>] [[-Setting] <Object>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Edit-FalconContentPolicy -InputObject <Object[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /policy/entities/content-update/v1
```
### falconpy
[updateContentUpdatePolicies](https://github.com/CrowdStrike/falconpy/wiki/policy#updateContentUpdatePolicies)
## USAGE

_2024-12-19: PSFalcon v2.2.8_
