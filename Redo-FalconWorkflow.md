# Redo-FalconWorkflow
## SYNOPSIS
Resume or retry a failed Falcon Fusion workflow execution
## DESCRIPTION
Requires 'Workflow: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Workflow identifier||||X|X|
## SYNTAX
```powershell
Redo-FalconWorkflow -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /workflows/entities/execution-actions/v1
```
### falconpy
[WorkflowExecutionsAction](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowExecutionsAction)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
