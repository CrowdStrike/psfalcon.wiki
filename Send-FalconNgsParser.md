# Send-FalconNgsParser
## SYNOPSIS
Create a Falcon NGSIEM parser from a YAML template
## DESCRIPTION
Requires 'NGSIEM Parsers: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Parser name||||||
|Repository|String|Repository name|||`parsers-repository`||X|
|Path|String|Path to YAML template|||||X|
## SYNTAX
```powershell
Send-FalconNgsParser [-Name] <String> [-Repository] <String> [-Path] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /ngsiem-content/entities/parsers-template/v1
```
### falconpy
[CreateParserFromTemplate](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#CreateParserFromTemplate)
## USAGE

_2025-09-02: PSFalcon v2.2.9_