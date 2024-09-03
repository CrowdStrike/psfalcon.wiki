# Get-FalconWorkflowTrigger
## SYNOPSIS
Search for Falcon Fusion workflow triggers
## DESCRIPTION
Requires 'Workflow: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
## SYNTAX
```powershell
Get-FalconWorkflowTrigger [[-Filter] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /workflows/combined/triggers/v1
```
### falconpy
[WorkflowTriggersCombined](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowTriggersCombined)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
