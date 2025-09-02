# Update-FalconNgsSavedQuery
## SYNOPSIS
Update a Falcon NGSIEM saved query using a YAML template
## DESCRIPTION
Requires 'NGSIEM Saved Queries: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Saved query identifier|||||X|
|Domain|String|Repository or view|||`all`<BR>`falcon`<BR>`third-party`||X|
|Path|String|Path to YAML template|||||X|
## SYNTAX
```powershell
Update-FalconNgsSavedQuery [-Id] <String> [-Domain] <String> [-Path] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /ngsiem-content/entities/savedqueries-template/v1
```
### falconpy
[UpdateSavedQueryFromTemplate](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#UpdateSavedQueryFromTemplate)
## USAGE

_2025-09-02: PSFalcon v2.2.9_