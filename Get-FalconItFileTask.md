# Get-FalconItFileTask
## SYNOPSIS
Search for Falcon for IT tasks associated with a given file
## DESCRIPTION
Requires 'IT Automation - Tasks: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|File identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`access_type`<BR>`created_by`<BR>`created_time`<BR>`last_run_time`<BR>`modified_by`<BR>`modified_time`<BR>`name`<BR>`runs`<BR>`task_type`||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconItFileTask [-Id] <String> [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /it-automation/combined/associated-tasks/v1
```
### falconpy
[ITAutomationGetAssociatedTasks](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetAssociatedTasks)
## USAGE

_2025-09-02: PSFalcon v2.2.9_