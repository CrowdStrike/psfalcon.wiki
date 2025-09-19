# Get-FalconWorkflowInput
## SYNOPSIS
Retrieve information about Falcon Fusion SOAR workflow human inputs
## DESCRIPTION
Requires 'Workflow: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Human input identifier||||X|X|
## SYNTAX
```powershell
Get-FalconWorkflowInput [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /workflows/entities/human-inputs/v1
```
### falconpy
[WorkflowGetHumanInputV1](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowGetHumanInputV1)
## USAGE

_2025-09-19: PSFalcon v2.2.9_