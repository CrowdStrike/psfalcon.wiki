# Get-FalconFileVantageAction
## SYNOPSIS
Search for Falcon FileVantage actions
## DESCRIPTION
Requires 'Falcon FileVantage: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|FileVantage action identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`status`<BR>`operation_type`||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconFileVantageAction [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconFileVantageAction -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /filevantage/entities/actions/v1
GET /filevantage/queries/actions/v1
```
### falconpy
[queryActionsMixin0](https://github.com/CrowdStrike/falconpy/wiki/filevantage#queryActionsMixin0)<BR>[getActionsMixin0](https://github.com/CrowdStrike/falconpy/wiki/filevantage#getActionsMixin0)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
