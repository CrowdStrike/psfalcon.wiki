# Remove-FalconItTaskGroup
## SYNOPSIS
Remove Falcon for IT task groups
## DESCRIPTION
Requires 'IT Automation - Tasks: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Task group identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconItTaskGroup [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /it-automation/entities/task-groups/v1
```
## USAGE

_2025-08-04: PSFalcon v2.2.9_
