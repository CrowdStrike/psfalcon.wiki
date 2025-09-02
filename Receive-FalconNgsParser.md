# Receive-FalconNgsParser
## SYNOPSIS
Download a Falcon NGSIEM parser YAML template
## DESCRIPTION
Requires 'NGSIEM Parsers: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Path|String|Destination path||||||
|Id|String|Parser identifier|||||X|
|Repository|String|Repository name|||`parsers-repository`||X|
|Force|Switch|Overwrite an existing file when present||||||
## SYNTAX
```powershell
Receive-FalconNgsParser [[-Path] <String>] [-Id] <String> [-Repository] <String> [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /ngsiem-content/entities/parsers-template/v1
```
### falconpy
[GetParserTemplate](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#GetParserTemplate)
## USAGE

_2025-09-02: PSFalcon v2.2.9_