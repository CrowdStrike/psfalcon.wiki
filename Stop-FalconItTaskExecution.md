# Stop-FalconItTaskExecution
## SYNOPSIS
Cancel a Falcon for IT task execution
## DESCRIPTION
Requires 'IT Automation - Task Executions: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Task execution identifier||||X|X|
## SYNTAX
```powershell
Stop-FalconItTaskExecution [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /it-automation/entities/task-execution-cancel/v1
```
### falconpy
[ITAutomationCancelTaskExecution](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationCancelTaskExecution)
## USAGE
```powershell
Stop-FalconItTaskExecution -Id <id>
```
_2025-09-22: PSFalcon v2.2.9_