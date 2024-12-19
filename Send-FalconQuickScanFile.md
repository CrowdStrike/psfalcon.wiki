# Send-FalconQuickScanFile
## SYNOPSIS
Upload a file for submission to Falcon QuickScan Pro
## DESCRIPTION
Requires 'QuickScan Pro: Write'. Maximum file size is 256MB.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Scan|Boolean|Initiate a QuickScan Pro scan once upload is complete||||||
|Path|String|Path to local file|||||X|
## SYNTAX
```powershell
Send-FalconQuickScanFile [[-Scan] <Boolean>] [-Path] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /quickscanpro/entities/files/v1
```
### falconpy
[UploadFileQuickScanPro](https://github.com/CrowdStrike/falconpy/wiki/quickscanpro#UploadFileQuickScanPro)
## USAGE

_2024-12-19: PSFalcon v2.2.8_
