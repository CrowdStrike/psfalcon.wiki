# Export-FalconWorkflow
## SYNOPSIS
Export a Falcon Fusion SOAR workflow YAML
## DESCRIPTION
Requires 'Workflow: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Sanitize|Boolean|Remove potentially identifiable information before export||||||
|Path|String|Destination path. If not provided, a file will be created in the local directory using the workflow identifier.||||||
|Id|String|Workflow identifier||||X|X|
|Force|Switch|Overwrite an existing file when present||||||
## SYNTAX
```powershell
Export-FalconWorkflow [[-Sanitize] <Boolean>] [[-Path] <String>] -Id <String> [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /workflows/entities/definitions/export/v1
```
### falconpy
[WorkflowDefinitionsExport](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowDefinitionsExport)
## USAGE

_2025-09-19: PSFalcon v2.2.9_