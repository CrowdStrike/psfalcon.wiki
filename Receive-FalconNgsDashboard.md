# Receive-FalconNgsDashboard
## SYNOPSIS
Download a Falcon NGSIEM dashboard YAML template
## DESCRIPTION
Requires 'NGSIEM Dashboards: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Path|String|Destination path||||||
|Id|String|Dashboard identifier|||||X|
|Domain|String|Repository or view|||`all`<BR>`dashboards`<BR>`falcon`<BR>`third-party`||X|
|Force|Switch|Overwrite an existing file when present||||||
## SYNTAX
```powershell
Receive-FalconNgsDashboard [[-Path] <String>] [-Id] <String> [-Domain] <String> [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /ngsiem-content/entities/dashboards-template/v1
```
### falconpy
[GetDashboardTemplate](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#GetDashboardTemplate)
## USAGE

_2025-09-02: PSFalcon v2.2.9_