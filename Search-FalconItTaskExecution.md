# Search-FalconItTaskExecution
## SYNOPSIS
Start a search job for Falcon for IT task execution results
## DESCRIPTION
Requires 'IT Automation - Task Executions: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String[]|One or more [Falcon Query Language](Filtering-Results) expressions to limit results||||||
|GroupBy|String[]|One or more fields to group results||||||
|Start|String|Start time of search||||||
|End|String|End time of search||||||
|Id|String|Task execution identifier||||X|X|
## SYNTAX
```powershell
Search-FalconItTaskExecution [[-Filter] <String[]>] [[-GroupBy] <String[]>] [[-Start] <String>] [[-End] <String>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /it-automation/entities/task-execution-results-search/v1
```
### falconpy
[ITAutomationStartExecutionResultsSearch](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationStartExecutionResultsSearch)
## USAGE
### Perform an asynchronous search for task execution results
```powershell
Search-FalconItTaskExecution -GroupBy 'result.script_output' -Id <id> -Start '-90d'
```

_2025-09-02: PSFalcon v2.2.9_