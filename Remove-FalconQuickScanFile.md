# Remove-FalconQuickScanFile
## SYNOPSIS
Remove a file previously uploaded to Falcon QuickScan Pro
## DESCRIPTION
Requires 'QuickScan Pro: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Sample identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconQuickScanFile [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /quickscanpro/entities/files/v1
```
### falconpy
[DeleteFile](https://github.com/CrowdStrike/falconpy/wiki/quickscanpro#DeleteFile)
## USAGE

_2024-12-19: PSFalcon v2.2.8_
