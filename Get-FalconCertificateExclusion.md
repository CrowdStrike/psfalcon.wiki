# Get-FalconCertificateExclusion
## SYNOPSIS
Search for certificate-based Machine Learning exclusions
## DESCRIPTION
Requires 'Machine Learning exclusions: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Exclusion identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Sort|String|Property and direction to sort results|||`created_by.asc`<BR>`created_by.desc`<BR>`created_on.asc`<BR>`created_on.desc`<BR>`modified_by.asc`<BR>`modified_by.desc`<BR>`modified_on.asc`<BR>`modified_on.desc`<BR>`name.asc`<BR>`name.desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`100`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconCertificateExclusion [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconCertificateExclusion -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /exclusions/entities/cert-based-exclusions/v1
GET /exclusions/queries/cert-based-exclusions/v1
```
### falconpy
[cb_exclusions_query_v1](https://github.com/CrowdStrike/falconpy/wiki/exclusions#cb_exclusions_query_v1)<BR>[cb_exclusions_get_v1](https://github.com/CrowdStrike/falconpy/wiki/exclusions#cb_exclusions_get_v1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
