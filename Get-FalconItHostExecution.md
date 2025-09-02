# Get-FalconItHostExecution
## SYNOPSIS
Search for host results of Falcon for IT task executions
## DESCRIPTION
Requires 'IT Automation - Task Executions: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Task execution identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`end_time`<BR>`start_time`<BR>`status`<BR>`total_results`||||||
|Sort|String|Property and direction to sort results|||`end_time\|asc`<BR>`end_time\|desc`<BR>`start_time\|asc`<BR>`start_time\|desc`<BR>`status\|asc`<BR>`status\|desc`<BR>`total_results\|asc`<BR>`total_results\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconItHostExecution [-Id] <String[]> [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /it-automation/entities/task-execution-host-status/v1
```
### falconpy
[ITAutomationGetTaskExecutionHostStatus](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetTaskExecutionHostStatus)
## USAGE
### Get status for hosts in a task execution
```powershell
Get-FalconItHostExecution -Id <id>
```

_2025-09-02: PSFalcon v2.2.9_