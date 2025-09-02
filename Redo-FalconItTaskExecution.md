# Redo-FalconItTaskExecution
## SYNOPSIS
Retry a Falcon for IT task execution
## DESCRIPTION
Requires 'IT Automation - Task Executions: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|RunType|String|Hosts to target during retry attempt|||`failed`<BR>`hosts`<BR>`offline`<BR>`target`|||
|Id|String|Task execution identifier||||X|X|
## SYNTAX
```powershell
Redo-FalconItTaskExecution [-RunType] <String> [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /it-automation/entities/task-execution-rerun/v1
```
### falconpy
[ITAutomationRerunTaskExecution](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationRerunTaskExecution)
## USAGE
### Rerun a task execution
```powershell
Redo-FalconItTaskExecution -RunType failed -Id <id>
```

_2025-09-02: PSFalcon v2.2.9_