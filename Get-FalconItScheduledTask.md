# Get-FalconItScheduledTask
## SYNOPSIS
Search for Falcon for IT scheduled tasks
## DESCRIPTION
Requires 'IT Automation - Tasks: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Scheduled task identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`created_by`<BR>`created_time`<BR>`end_time`<BR>`is_active`<BR>`last_run`<BR>`modified_by`<BR>`modified_time`<BR>`start_time`<BR>`task_id`<BR>`task_name`<BR>`task_type`||||||
|Sort|String|Property and direction to sort results|||`created_by\|asc`<BR>`created_by\|desc`<BR>`created_time\|asc`<BR>`created_time\|desc`<BR>`end_time\|asc`<BR>`end_time\|desc`<BR>`last_run\|asc`<BR>`last_run\|desc`<BR>`modified_by\|asc`<BR>`modified_by\|desc`<BR>`modified_time\|asc`<BR>`modified_time\|desc`<BR>`start_time\|asc`<BR>`start_time\|desc`<BR>`task_id\|asc`<BR>`task_id\|desc`<BR>`task_name\|asc`<BR>`task_name\|desc`<BR>`task_type\|asc`<BR>`task_type\|desc`|||
|Limit|Int32|Maximum number of results per request|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconItScheduledTask [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItScheduledTask -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItScheduledTask [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] -Detailed [-All] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /it-automation/combined/scheduled-tasks/v1
GET /it-automation/entities/scheduled-tasks/v1
GET /it-automation/queries/scheduled-tasks/v1
```
### falconpy
[ITAutomationSearchScheduledTasks](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationSearchScheduledTasks)<BR>[ITAutomationGetScheduledTasks](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetScheduledTasks)<BR>[ITAutomationCombinedScheduledTasks](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationCombinedScheduledTasks)
## USAGE
### Retrieve details of a scheduled task
```powershell
Get-FalconItScheduledTask -Id <id>
```
### Search for scheduled task identifiers
```powershell
Get-FalconItScheduledTask -Filter "created_by:'test.user@crowdstrike.com'" -Sort start_time -Limit 10
```
### Search for details of scheduled tasks
```powershell
Get-FalconItScheduledTask -Filter "created_by:'test.user@crowdstrike.com'" -Sort start_time -Limit 1 -Detailed
```

_2025-09-02: PSFalcon v2.2.9_