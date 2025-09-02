# Get-FalconItPolicy
## SYNOPSIS
Search for Falcon for IT policies
## DESCRIPTION
Requires 'IT Automation - Policies: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Policy identifier||||X|X|
|Platform|String|Operating system platform|||`Windows`<BR>`Mac`<BR>`Linux`|||
|Sort|String|Property and direction to sort results|||`created_timestamp\|asc`<BR>`created_timestamp\|desc`<BR>`modified_timestamp\|asc`<BR>`modified_timestamp\|desc`<BR>`precedence\|asc`<BR>`precedence\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconItPolicy [-Platform] <String> [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconItPolicy -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /it-automation/entities/policies/v1
GET /it-automation/queries/policies/v1
```
### falconpy
[ITAutomationQueryPolicies](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationQueryPolicies)<BR>[ITAutomationGetPolicies](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationGetPolicies)
## USAGE
### List policy identifiers
```powershell
Get-FalconItPolicy -Platform Linux -Sort 'modified_timestamp|desc'
```
### Retrieve details about a specific policy
```powershell
Get-FalconItPolicy -Id <id>
```

_2025-09-02: PSFalcon v2.2.9_