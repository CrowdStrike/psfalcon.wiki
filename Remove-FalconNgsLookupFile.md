# Remove-FalconNgsLookupFile
## SYNOPSIS
Remove Falcon NGSIEM lookup files
## DESCRIPTION
Requires 'NGSIEM Lookup Files: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filename|String|Lookup file name|||||X|
|Domain|String|Repository or view|||`all`<BR>`falcon`<BR>`parsers-repository`<BR>`third-party`||X|
## SYNTAX
```powershell
Remove-FalconNgsLookupFile [-Filename] <String> [-Domain] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /ngsiem-content/entities/lookupfiles/v1
```
### falconpy
[DeleteLookupFile](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#DeleteLookupFile)
## USAGE

_2025-09-02: PSFalcon v2.2.9_