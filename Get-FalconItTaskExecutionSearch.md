# Get-FalconItTaskExecutionSearch
## SYNOPSIS
Retrieve results for a Falcon for IT task execution search job, or host results from a search job
## DESCRIPTION
Requires 'IT Automation - Task Executions: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Task execution search identifier||||X|X|
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request [default: 500]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|HostResult|Switch|Display host execution results from search job||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconItTaskExecutionSearch [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItTaskExecutionSearch [-Id] <String> [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] -HostResult [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /it-automation/entities/task-execution-results-search/v1
GET /it-automation/entities/task-execution-results/v1
```
### falconpy
[ITAutomationGetExecutionResultsSearchStatus](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetExecutionResultsSearchStatus)<BR>[ITAutomationGetExecutionResults](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetExecutionResults)
## USAGE
### Retrieve the results of a task execution search
```powershell
Get-FalconItTaskExecutionSearch -Id <id>
```
### Retrieve the host results for a task execution search
```powershell
Get-FalconItTaskExecutionSearch -Id <id> -HostResult
```

_2025-09-02: PSFalcon v2.2.9_