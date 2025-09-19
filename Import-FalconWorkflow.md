# Import-FalconWorkflow
## SYNOPSIS
Import a Falcon Fusion SOAR workflow YAML
## DESCRIPTION
Requires 'Workflow: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Workflow name||||||
|ValidateOnly|Boolean|Validate workflow without creating it||||||
|Path|String|Path to Falcon Fusion SOAR workflow YAML|||||X|
## SYNTAX
```powershell
Import-FalconWorkflow [[-Name] <String>] [[-ValidateOnly] <Boolean>] [-Path] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /workflows/entities/definitions/import/v1
```
### falconpy
[WorkflowDefinitionsImport](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowDefinitionsImport)
## USAGE

_2025-09-19: PSFalcon v2.2.9_