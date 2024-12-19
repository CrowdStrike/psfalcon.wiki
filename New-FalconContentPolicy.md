# New-FalconContentPolicy
## SYNOPSIS
Create Content Update policies
## DESCRIPTION
Requires 'Content Update Policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|InputObject|Object[]|One or more policies to create in a single request||||X||
|Name|String|Policy name||||||
|Description|String|Policy description||||||
|Setting|Object|Hashtable of policy settings||||||
## SYNTAX
```powershell
New-FalconContentPolicy [-Name] <String> [[-Description] <String>] [[-Setting] <Object>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
New-FalconContentPolicy -InputObject <Object[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /policy/entities/content-update/v1
```
### falconpy
[createContentUpdatePolicies](https://github.com/CrowdStrike/falconpy/wiki/policy#createContentUpdatePolicies)
## USAGE

_2024-12-19: PSFalcon v2.2.8_
