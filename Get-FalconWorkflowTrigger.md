# Get-FalconWorkflowTrigger
## SYNOPSIS
Search for Falcon Fusion SOAR workflow triggers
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

_2025-09-19: PSFalcon v2.2.9_