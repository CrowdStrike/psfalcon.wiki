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
## USAGE

_2025-08-05: PSFalcon v2.2.9_
