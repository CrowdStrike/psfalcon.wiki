# Get-FalconNgsLookupFile
## SYNOPSIS
Search for Falcon NGSIEM lookup files
## DESCRIPTION
Requires 'NGSIEM Lookup Files: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filename|String|Lookup file name|||||X|
|Domain|String|Repository or view to search|||`all`<BR>`dashboards`<BR>`falcon`<BR>`parsers-repository`<BR>`third-party`||X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Limit|String|Maximum number of results per request [default: 50]||||||
|Offset|String|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconNgsLookupFile [-Domain] <String> [[-Filter] <String>] [[-Limit] <String>] [-Offset <String>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconNgsLookupFile [-Filename] <String> [-Domain] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /ngsiem-content/entities/lookupfiles/v1
GET /ngsiem-content/queries/lookupfiles/v1
```
### falconpy
[ListLookupFiles](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#ListLookupFiles)<BR>[GetLookupFile](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#GetLookupFile)
## USAGE

_2025-09-02: PSFalcon v2.2.9_