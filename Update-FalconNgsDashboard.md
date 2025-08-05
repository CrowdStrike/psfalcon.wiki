# Update-FalconNgsDashboard
## SYNOPSIS
Update a Falcon NGSIEM dashboard using a YAML template
## DESCRIPTION
Requires 'NGSIEM Dashboards: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Dashboard identifier|||||X|
|Domain|String|Repository or view|||`all`<BR>`falcon`<BR>`parsers-repository`<BR>`third-party`||X|
|Path|String|Path to YAML template|||||X|
## SYNTAX
```powershell
Update-FalconNgsDashboard [-Id] <String> [-Domain] <String> [-Path] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /ngsiem-content/entities/dashboards-template/v1
```
## USAGE

_2025-08-05: PSFalcon v2.2.9_
