# Get-FalconWorkflow
## SYNOPSIS
Search for Falcon Fusion SOAR workflows
## DESCRIPTION
Requires 'Workflow: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Workflow execution identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`activities`<BR>`activity_id`<BR>`change_log`<BR>`description`<BR>`enabled`<BR>`id`<BR>`input_field_types`<BR>`last_modified_by_email`<BR>`last_modified_by_timestamp`<BR>`name`<BR>`template.id`<BR>`trigger`<BR>`trigger.id`<BR>`trigger.type`<BR>`version`<BR><BR>Execution:<BR>`activity_names`<BR>`cid`<BR>`completed_timestamp`<BR>`customer_name`<BR>`definition_id`<BR>`definition_name`<BR>`definition_version`<BR>`id`<BR>`last_modified_by_email`<BR>`source_event_id`<BR>`source_event_url`<BR>`started_timestamp`<BR>`status`<BR>`step`<BR>`trigger_name`<BR>`ui_status`||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request|`1`|`500`||||
|Offset|String|Position to begin retrieving results||||||
|Execution|Switch|Retrieve information about workflow executions||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconWorkflow [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <String>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconWorkflow -Id <String[]> -Execution [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconWorkflow [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <String>] -Execution [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /workflows/combined/definitions/v1
GET /workflows/combined/executions/v1
GET /workflows/entities/execution-results/v1
```
### falconpy
[WorkflowDefinitionsCombined](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowDefinitionsCombined)<BR>[WorkflowExecutionResults](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowExecutionResults)<BR>[WorkflowExecutionsCombined](https://github.com/CrowdStrike/falconpy/wiki/workflows#WorkflowExecutionsCombined)
## USAGE

_2025-09-19: PSFalcon v2.2.9_