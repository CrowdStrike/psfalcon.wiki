# New-FalconItUserGroup
## SYNOPSIS
Create a Falcon for IT user group
## DESCRIPTION
Requires 'IT Automation - User Groups: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|User group name|||||X|
|Description|String|User group description|||||X|
## SYNTAX
```powershell
New-FalconItUserGroup [-Name] <String> [[-Description] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /it-automation/entities/it-user-groups/v1
```
### falconpy
[ITAutomationCreateUserGroup](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationCreateUserGroup)
## USAGE

_2025-08-25: PSFalcon v2.2.9_
