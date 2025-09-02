# Get-FalconItTaskExecution
## SYNOPSIS
Search for Falcon for IT task executions
## DESCRIPTION
Requires 'IT Automation - Task Executions: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Task execution identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`end_time`<BR>`run_by`<BR>`run_type`<BR>`start_time`<BR>`status`<BR>`task_id`<BR>`task_name`<BR>`task_type`||||||
|Sort|String|Property and direction to sort results|||`end_time\|asc`<BR>`end_time\|desc`<BR>`run_by\|asc`<BR>`run_by\|desc`<BR>`run_type\|asc`<BR>`run_type\|desc`<BR>`start_time\|asc`<BR>`start_time\|desc`<BR>`status\|asc`<BR>`status\|desc`<BR>`task_id\|asc`<BR>`task_id\|desc`<BR>`task_name\|asc`<BR>`task_name\|desc`<BR>`task_type\|asc`<BR>`task_type\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconItTaskExecution [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItTaskExecution -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItTaskExecution [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] -Detailed [-All] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /it-automation/combined/task-executions/v1
GET /it-automation/entities/task-executions/v1
GET /it-automation/queries/task-executions/v1
```
### falconpy
[ITAutomationSearchTaskExecutions](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationSearchTaskExecutions)<BR>[ITAutomationGetTaskExecution](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetTaskExecution)<BR>[ITAutomationGetTaskExecutionsByQuery](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetTaskExecutionsByQuery)
## USAGE
### Retrieve detail about a specific task execution
```powershell
Get-FalconItTaskExecution -Id <id>
```
### List task execution identifiers
```powershell
Get-FalconItTaskExecution
```
### List task executions and their details
```powershell
Get-FalconItTaskExecution -Detailed
```

_2025-09-02: PSFalcon v2.2.9_