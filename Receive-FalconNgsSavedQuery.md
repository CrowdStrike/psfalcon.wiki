# Receive-FalconNgsSavedQuery
## SYNOPSIS
Download a Falcon NGSIEM saved query YAML template
## DESCRIPTION
Requires 'NGSIEM Saved Queries: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Path|String|Destination path||||||
|Id|String|Saved query identifier|||||X|
|Domain|String|Repository or view|||`all`<BR>`dashboards`<BR>`falcon`<BR>`third-party`||X|
|Force|Switch|Overwrite an existing file when present||||||
## SYNTAX
```powershell
Receive-FalconNgsSavedQuery [[-Path] <String>] [-Id] <String> [-Domain] <String> [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /ngsiem-content/entities/savedqueries-template/v1
```
### falconpy
[GetSavedQueryTemplate](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#GetSavedQueryTemplate)
## USAGE

_2025-09-02: PSFalcon v2.2.9_