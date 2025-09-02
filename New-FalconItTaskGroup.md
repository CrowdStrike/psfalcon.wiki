# New-FalconItTaskGroup
## SYNOPSIS
Create Falcon for IT task groups
## DESCRIPTION
Requires 'IT Automation - Tasks: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Name of the task group|||||X|
|Description|String|Description of the task group|||||X|
|AccessType|String|Access type|||`Public`<BR>`Shared`||X|
|TaskId|String[]|Task identifiers to assign|||||X|
|UserGroupId|String[]|User group identifiers (for 'Shared' AccessType)|||||X|
|UserId|String[]|Assigned user identifiers (for 'Shared' AccessType)|||||X|
## SYNTAX
```powershell
New-FalconItTaskGroup [-Name] <String> [[-Description] <String>] [[-AccessType] <String>] [[-TaskId] <String[]>] [[-UserGroupId] <String[]>] [[-UserId] <String[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /it-automation/entities/task-groups/v1
```
### falconpy
[ITAutomationCreateTaskGroup](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationCreateTaskGroup)
## USAGE
### Create a task group
```powershell
New-FalconItTaskGroup -Name Group1 -Description 'This is a task group' -AccessType Shared -TaskId <id>,<id> -UserId <id>
```

_2025-09-02: PSFalcon v2.2.9_