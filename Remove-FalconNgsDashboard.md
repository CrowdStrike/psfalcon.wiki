# Remove-FalconNgsDashboard
## SYNOPSIS
Remove Falcon NGSIEM dashboards
## DESCRIPTION
Requires 'NGSIEM Dashboards: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Dashboard identifier|||||X|
|Domain|String|Repository or view|||`all`<BR>`dashboards`<BR>`falcon`<BR>`third-party`||X|
## SYNTAX
```powershell
Remove-FalconNgsDashboard [-Id] <String> [-Domain] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /ngsiem-content/entities/dashboards/v1
```
### falconpy
[DeleteDashboard](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#DeleteDashboard)
## USAGE

_2025-09-02: PSFalcon v2.2.9_