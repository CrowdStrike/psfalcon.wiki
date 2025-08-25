# Edit-FalconItUserGroup
## SYNOPSIS
Modify a Falcon for IT user group
## DESCRIPTION
Requires 'IT Automation - User Groups: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|User group name|||||X|
|Description|String|User group description|||||X|
|AddUserId|String[]|User identifiers to add|||||X|
|RemoveUserId|String[]|User identifiers to add|||||X|
|Id|String|User group identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconItUserGroup [[-Name] <String>] [[-Description] <String>] [[-AddUserId] <String[]>] [[-RemoveUserId] <String[]>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /it-automation/entities/it-user-groups/v1
```
### falconpy
[ITAutomationUpdateUserGroup](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationUpdateUserGroup)
## USAGE

_2025-08-25: PSFalcon v2.2.9_
