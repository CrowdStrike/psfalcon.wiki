# Get-FalconItUserGroup
## SYNOPSIS
Search for Falcon for IT user groups
## DESCRIPTION
Requires 'IT Automation - User Groups: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|User group identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`created_by`<BR>`created_time`<BR>`description`<BR>`modified_by`<BR>`modified_time`<BR>`name`||||||
|Sort|String|Property and direction to sort results|||`created_by\|asc`<BR>`created_by\|desc`<BR>`created_time\|asc`<BR>`created_time\|desc`<BR>`modified_by\|asc`<BR>`modified_by\|desc`<BR>`modified_time\|asc`<BR>`modified_time\|desc`<BR>`name\|asc`<BR>`name\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`1000`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconItUserGroup [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItUserGroup -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /it-automation/entities/it-user-groups/v1
GET /it-automation/queries/it-user-groups/v1
```
### falconpy
[ITAutomationSearchUserGroup](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationSearchUserGroup)<BR>[ITAutomationGetUserGroup](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetUserGroup)
## USAGE

_2025-08-25: PSFalcon v2.2.9_
