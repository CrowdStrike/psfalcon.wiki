# Get-FalconWorkflowAction
## SYNOPSIS
Search for Falcon Fusion SOAR workflow actions
## DESCRIPTION
Requires 'Workflow: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request|`1`|`500`||||
|Offset|String|Position to begin retrieving results||||||
|Library|Switch|||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconWorkflowAction [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <String>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconWorkflowAction [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <String>] -Library [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /workflows/combined/activities/v1
GET /workflows/combined/activity-content/v1
```
### falconpy
[WorkflowActivitiesCombined](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowActivitiesCombined)<BR>[WorkflowActivitiesContentCombined](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowActivitiesContentCombined)
## USAGE

_2025-09-19: PSFalcon v2.2.9_