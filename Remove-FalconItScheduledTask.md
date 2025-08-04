# Remove-FalconItScheduledTask
## SYNOPSIS
Remove Falcon for IT scheduled tasks
## DESCRIPTION
Requires 'IT Automation - Task Executions: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Scheduled task identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconItScheduledTask [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /it-automation/entities/scheduled-tasks/v1
```
## USAGE

_2025-08-04: PSFalcon v2.2.9_
