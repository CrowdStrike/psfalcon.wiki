# Remove-FalconItTask
## SYNOPSIS
Remove Falcon for IT tasks
## DESCRIPTION
Requires 'IT Automation - Tasks: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Task identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconItTask [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /it-automation/entities/tasks/v1
```
### falconpy
[ITAutomationDeleteTask](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationDeleteTask)
## USAGE
### Delete tasks
```powershell
Remove-FalconItTask -Id <id>, <id>
```
_2025-09-02: PSFalcon v2.2.9_