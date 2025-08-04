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
## USAGE

_2025-08-04: PSFalcon v2.2.9_
