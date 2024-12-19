# Get-FalconSnapshotScan
## SYNOPSIS
Retrieve Falcon Cloud Security snapshot scan reports
## DESCRIPTION
Requires 'Snapshot: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Asset identifier||||X|X|
## SYNTAX
```powershell
Get-FalconSnapshotScan [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /snapshots/entities/scanreports/v1
```
### falconpy
[GetScanReport](https://github.com/CrowdStrike/falconpy/wiki/cloud-snapshots#GetScanReport)
## USAGE

_2024-12-19: PSFalcon v2.2.8_
