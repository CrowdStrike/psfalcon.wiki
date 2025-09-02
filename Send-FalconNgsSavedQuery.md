# Send-FalconNgsSavedQuery
## SYNOPSIS
Create a Falcon NGSIEM saved query from a YAML template
## DESCRIPTION
Requires 'NGSIEM Saved Queries: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Domain|String|Repository or view|||`all`<BR>`falcon`<BR>`third-party`||X|
|Path|String|Path to YAML template|||||X|
## SYNTAX
```powershell
Send-FalconNgsSavedQuery [-Domain] <String> [-Path] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /ngsiem-content/entities/savedqueries-template/v1
```
### falconpy
[CreateSavedQuery](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#CreateSavedQuery)
## USAGE

_2025-09-02: PSFalcon v2.2.9_