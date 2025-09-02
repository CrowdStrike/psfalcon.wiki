# Remove-FalconNgsParser
## SYNOPSIS
Remove Falcon NGSIEM parsers
## DESCRIPTION
Requires 'NGSIEM Parsers: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Parser identifier|||||X|
|Repository|String|Repository|||`parsers-repository`||X|
## SYNTAX
```powershell
Remove-FalconNgsParser [-Id] <String> [-Repository] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /ngsiem-content/entities/parsers/v1
```
### falconpy
[DeleteParser](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#DeleteParser)
## USAGE

_2025-09-02: PSFalcon v2.2.9_