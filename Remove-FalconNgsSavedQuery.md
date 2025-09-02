# Remove-FalconNgsSavedQuery
## SYNOPSIS
Remove Falcon NGSIEM saved queries
## DESCRIPTION
Requires 'NGSIEM Saved Queries: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Saved query identifier|||||X|
|Domain|String|Repository or view|||`all`<BR>`dashboards`<BR>`falcon`<BR>`third-party`||X|
## SYNTAX
```powershell
Remove-FalconNgsSavedQuery [-Id] <String> [-Domain] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /ngsiem-content/entities/savedqueries/v1
```
### falconpy
[DeleteSavedQuery](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#DeleteSavedQuery)
## USAGE

_2025-09-02: PSFalcon v2.2.9_