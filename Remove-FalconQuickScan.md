# Remove-FalconQuickScan
## SYNOPSIS
Remove Falcon QuickScan Pro results
## DESCRIPTION
Requires 'QuickScan Pro: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Scan identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconQuickScan [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /quickscanpro/entities/scans/v1
```
### falconpy
[DeleteScanResult](https://github.com/CrowdStrike/falconpy/wiki/quickscanpro#DeleteScanResult)
## USAGE

_2024-12-19: PSFalcon v2.2.8_
