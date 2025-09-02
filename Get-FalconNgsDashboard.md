# Get-FalconNgsDashboard
## SYNOPSIS
Search for Falcon NGSIEM dashboards
## DESCRIPTION
Requires 'NGSIEM Dashboards: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Dashboard identifier|||||X|
|Domain|String|Repository or view to search|||`all`<BR>`dashboards`<BR>`falcon`<BR>`third-party`||X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Limit|String|Maximum number of results per request [default: 50]||||||
|Offset|String|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconNgsDashboard [-Domain] <String> [[-Filter] <String>] [[-Limit] <String>] [-Offset <String>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconNgsDashboard [-Id] <String> [-Domain] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /ngsiem-content/entities/dashboards-template/v1
GET /ngsiem-content/queries/dashboards/v1
```
### falconpy
[ListDashboards](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#ListDashboards)<BR>[GetDashboardTemplate](https://github.com/CrowdStrike/falconpy/wiki/ngsiem-content#GetDashboardTemplate)
## USAGE

_2025-09-02: PSFalcon v2.2.9_