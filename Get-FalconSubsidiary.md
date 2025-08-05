# Get-FalconSubsidiary
## SYNOPSIS
Search for subsidiaries in Falcon Discover
## DESCRIPTION
Requires 'Falcon Discover: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Subsidiary identifier||||X|X|
|VersionId|String|Version identifier|||||X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Sort|String|Property and direction to sort results|||`name\|asc`<BR>`name\|desc`<BR>`primary_domain\|asc`<BR>`primary_domain\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`10000`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconSubsidiary [[-VersionId] <String>] [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconSubsidiary -Id <String[]> [[-VersionId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconSubsidiary [[-VersionId] <String>] [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] -Detailed [-All] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /fem/combined/ecosystem-subsidiaries/v1
GET /fem/entities/ecosystem-subsidiaries/v1
GET /fem/queries/ecosystem-subsidiaries/v1
```
### falconpy
[query_ecosystem_subsidiaries](https://github.com/CrowdStrike/falconpy/wiki/exposure-management#query_ecosystem_subsidiaries)<BR>[get_ecosystem_subsidiaries](https://github.com/CrowdStrike/falconpy/wiki/exposure-management#get_ecosystem_subsidiaries)<BR>[combined_ecosystem_subsidiaries](https://github.com/CrowdStrike/falconpy/wiki/exposure-management#combined_ecosystem_subsidiaries)
## USAGE

_2025-08-05: PSFalcon v2.2.9_
