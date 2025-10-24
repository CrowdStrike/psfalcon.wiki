# Get-FalconInstalledPatch
## SYNOPSIS
Search for Falcon Spotlight installed patches
## DESCRIPTION
Requires 'Vulnerabilities: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request|`1`|`400`||||
|After|String|Pagination token to retrieve the next set of results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconInstalledPatch [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-After <String>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /spotlight/combined/installed-patches/v1
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_