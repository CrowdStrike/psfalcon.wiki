# Remove-FalconContentPolicy
## SYNOPSIS
Remove Content Update policies
## DESCRIPTION
Requires 'Content Update Policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Policy identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconContentPolicy [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /policy/entities/content-update/v1
```
### falconpy
[deleteContentUpdatePolicies](https://github.com/CrowdStrike/falconpy/wiki/policy#deleteContentUpdatePolicies)
## USAGE

_2024-12-19: PSFalcon v2.2.8_
