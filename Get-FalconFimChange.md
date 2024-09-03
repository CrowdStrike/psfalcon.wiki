# Get-FalconFimChange
## SYNOPSIS
Search for Falcon FileVantage changes
## DESCRIPTION
Requires 'Falcon FileVantage: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|||||X|X|
|Filter|String|||||||
|Sort|String||||`action_timestamp\|asc`<BR>`action_timestamp\|desc`<BR>`ingestion_timestamp\|asc`<BR>`ingestion_timestamp\|desc`|||
|Limit|Int32||`1`|`5000`||||
|After|String|||||||
|Detailed|Switch|||||||
|All|Switch|||||||
|Total|Switch|||||||
## SYNTAX
```powershell
Get-FalconFileVantageChange [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-After <String>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconFileVantageChange -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## USAGE

_2024-09-03: PSFalcon v2.2.7_
