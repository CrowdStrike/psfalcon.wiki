# Get-FalconNgsParser
## SYNOPSIS
Search for Falcon NGSIEM parsers
## DESCRIPTION
Requires 'NGSIEM Parsers: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Parser identifier|||||X|
|Repository|String|Repository to search|||`parsers-repository`||X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Limit|String|Maximum number of results per request [default: 50]||||||
|Offset|String|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconNgsParser [-Repository] <String> [[-Filter] <String>] [[-Limit] <String>] [-Offset <String>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconNgsParser [-Id] <String> [-Repository] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /ngsiem-content/entities/parsers/v1
GET /ngsiem-content/queries/parsers/v1
```
### falconpy
[ListParsers](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#ListParsers)<BR>[GetParser](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#GetParser)
## USAGE

_2025-09-02: PSFalcon v2.2.9_