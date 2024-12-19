# Get-FalconHostAverage
## SYNOPSIS
List Falcon weekly average host count
## DESCRIPTION
Requires 'Sensor Usage: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
## SYNTAX
```powershell
Get-FalconHostAverage [[-Filter] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /billing-dashboards-usage/aggregates/weekly-average/v1
```
### falconpy
[GetSensorUsageWeekly](https://github.com/CrowdStrike/falconpy/wiki/billing-dashboards-usage#GetSensorUsageWeekly)
## USAGE

_2024-12-19: PSFalcon v2.2.8_
