# Receive-FalconPutFile
## SYNOPSIS
Download a Real-time Response 'put' file
## DESCRIPTION
Requires 'Real time response: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Path|String|Destination path|||||X|
|Id|String|'Put' file identifier||||X|X|
|Force|Switch|Overwrite an existing file when present||||||
## SYNTAX
```powershell
Receive-FalconPutFile [-Path] <String> [-Id] <String> [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /real-time-response/entities/put-file-contents/v1
```
### falconpy
[RTR_GetPutFileContents](https://github.com/CrowdStrike/falconpy/wiki/real-time-response#RTR_GetPutFileContents)
## USAGE

_2025-08-05: PSFalcon v2.2.9_
