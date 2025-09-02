# Get-FalconItTaskGroup
## SYNOPSIS
Search for Falcon for IT task groups
## DESCRIPTION
Requires 'IT Automation - Tasks: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Task group identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Sort|String|Property and direction to sort results|||`access_type\|asc`<BR>`access_type\|desc`<BR>`created_by\|asc`<BR>`created_by\|desc`<BR>`created_time\|asc`<BR>`created_time\|desc`<BR>`modified_by\|asc`<BR>`modified_by\|desc`<BR>`modified_time\|asc`<BR>`modified_time\|desc`<BR>`name\|asc`<BR>`name\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconItTaskGroup [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItTaskGroup -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItTaskGroup [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] -Detailed [-All] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /it-automation/combined/task-groups/v1
GET /it-automation/entities/task-groups/v1
GET /it-automation/queries/task-groups/v1
```
### falconpy
[ITAutomationSearchTaskGroups](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationSearchTaskGroups)<BR>[ITAutomationGetTaskGroups](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetTaskGroups)<BR>[ITAutomationGetTaskGroupsByQuery](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetTaskGroupsByQuery)
## USAGE
### Search for details about task groups
```powershell
Get-FalconItTaskGroup -Filter "name:'A group'" -Detailed
```
### List task group identifiers
```powershell
Get-FalconItTaskGroup
```
### Retrieve detail about a specific task group
```powershell
Get-FalconItTaskGroup -Id <id>
```

_2025-09-02: PSFalcon v2.2.9_