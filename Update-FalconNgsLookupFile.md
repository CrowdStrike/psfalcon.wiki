# Update-FalconNgsLookupFile
## SYNOPSIS
Update a Falcon NGSIEM lookup file using a YAML template
## DESCRIPTION
Requires 'NGSIEM Lookup Files: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filename|String||||||X|
|Domain|String|Repository or view|||`all`<BR>`falcon`<BR>`parsers-repository`<BR>`third-party`||X|
|Path|String|Path to YAML template|||||X|
## SYNTAX
```powershell
Update-FalconNgsLookupFile [-Filename] <String> [-Domain] <String> [-Path] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /ngsiem-content/entities/lookupfiles/v1
```
## USAGE

_2025-08-05: PSFalcon v2.2.9_
