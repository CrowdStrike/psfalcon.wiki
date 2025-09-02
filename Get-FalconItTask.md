# Get-FalconItTask
## SYNOPSIS
Search for Falcon for IT tasks
## DESCRIPTION
Requires 'IT Automation - Tasks: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Task identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`access_type`<BR>`created_by`<BR>`created_time`<BR>`last_run_time`<BR>`modified_by`<BR>`modified_time`<BR>`name`<BR>`runs`<BR>`task_type`||||||
|Sort|String|Property and direction to sort results|||`access_type\|asc`<BR>`access_type\|desc`<BR>`created_by\|asc`<BR>`created_by\|desc`<BR>`created_time\|asc`<BR>`created_time\|desc`<BR>`modified_by\|asc`<BR>`modified_by\|desc`<BR>`modified_time\|asc`<BR>`modified_time\|desc`<BR>`name\|asc`<BR>`name\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconItTask [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItTask -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItTask [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] -Detailed [-All] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /it-automation/combined/tasks/v1
GET /it-automation/entities/tasks/v1
GET /it-automation/queries/tasks/v1
```
### falconpy
[ITAutomationSearchTasks](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationSearchTasks)<BR>[ITAutomationGetTasks](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetTasks)<BR>[ITAutomationGetTasksByQuery](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetTasksByQuery)
## USAGE
### Search for task details
```powershell
Get-FalconItTask -Filter "created_by:'Test client'" -Limit 1 -Detailed
```
### List task identifiers
```powershell
Get-FalconItTask
```
### Retrieve a specific task
```powershell
Get-FalconItTask -Id <id>
```

_2025-09-02: PSFalcon v2.2.9_