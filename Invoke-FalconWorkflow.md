# Invoke-FalconWorkflow
## SYNOPSIS
Execute an on-demand Falcon Fusion SOAR workflow
## DESCRIPTION
Requires 'Workflow: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Cid|String[]|Target CID. Child CIDs are supported in Flight Control environments.||||||
|Key|String|Optional UUID used to help de-duplicate executions||||||
|Depth|Int32|Execution depth limit to help prevent execution loops from multiple workflow triggers|`1`|`4`||||
|SourceEventUrl|String|Optional source URL for auditing||||||
|Json|String|Json string to define workflow trigger key/value pairs||||||
|Name|String|Workflow name|||||X|
|Id|String[]|Workflow identifier||||X|X|
## SYNTAX
```powershell
Invoke-FalconWorkflow [[-Cid] <String[]>] [[-Key] <String>] [[-Depth] <Int32>] [[-SourceEventUrl] <String>] -Json <String> -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Invoke-FalconWorkflow [[-Cid] <String[]>] [[-Key] <String>] [[-Depth] <Int32>] [[-SourceEventUrl] <String>] -Json <String> -Name <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /workflows/entities/execute/v1
```
### falconpy
[WorkflowExecute](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowExecute)
## USAGE

_2025-09-19: PSFalcon v2.2.9_