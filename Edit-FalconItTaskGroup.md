# Edit-FalconItTaskGroup
## SYNOPSIS
Modify Falcon for IT task groups
## DESCRIPTION
Requires 'IT Automation - Tasks: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Task group identifier||||X|X|
|Name|String|Name of the task group|`1`|`200`|||X|
|Description|String|Description of the task group|`1`|`512`|||X|
|AccessType|String|Access type of the group|||`Public`<BR>`Shared`||X|
|AddTaskId|String[]|Task identifiers to add|||||X|
|AddUserGroupId|String[]|User group identifier to add|||||X|
|AddUserId|String[]|User identifier to add|||||X|
|RemoveTaskId|String[]|Task identifiers to remove|||||X|
|RemoveUserGroupId|String[]|User group identifier to remove|||||X|
|RemoveUserId|String[]|User identifier to remove|||||X|
## SYNTAX
```powershell
Edit-FalconItTaskGroup [-Id] <String> [[-Name] <String>] [[-Description] <String>] [[-AccessType] <String>] [[-AddTaskId] <String[]>] [[-AddUserGroupId] <String[]>] [[-AddUserId] <String[]>] [[-RemoveTaskId] <String[]>] [[-RemoveUserGroupId] <String[]>] [[-RemoveUserId] <String[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /it-automation/entities/task-groups/v1
```
### falconpy
[ITAutomationUpdateTaskGroup](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationUpdateTaskGroup)
## USAGE
### Modify a task group
```powershell
Edit-FalconItTaskGroup -Id <id> -Name 'taskgroup1.1' -Description 'This is an updated task group' -AccessType Shared -AddTaskId <id> -AddUserId <id> -RemoveTaskId <id>
```

_2025-09-02: PSFalcon v2.2.9_