# Send-FalconNgsDashboard
## SYNOPSIS
Create a Falcon NGSIEM dashboard from a YAML template
## DESCRIPTION
Requires 'NGSIEM Dashboards: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Dashboard name||||||
|Domain|String|Repository or view|||`all`<BR>`falcon`<BR>`third-party`||X|
|Path|String|Path to YAML template|||||X|
## SYNTAX
```powershell
Send-FalconNgsDashboard [-Name] <String> [-Domain] <String> [-Path] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /ngsiem-content/entities/dashboards-template/v1
```
### falconpy
[CreateDashboardFromTemplate](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#CreateDashboardFromTemplate)
## USAGE

_2025-09-02: PSFalcon v2.2.9_