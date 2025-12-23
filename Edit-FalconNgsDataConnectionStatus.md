# Edit-FalconNgsDataConnectionStatus
## SYNOPSIS
Update the status of a Falcon NGSIEM data connection
## DESCRIPTION
Requires 'NGSIEM Data Connections API: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Status|String|Status value|||`Pause`<BR>`Resume`|||
|Id|String|Data connection identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconNgsDataConnectionStatus [-Status] <String> [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /ngsiem/entities/connections/status/v1
```
### falconpy
[ExternalUpdateDataConnectionStatus](https://github.com/CrowdStrike/falconpy/wiki/ngsiem#ExternalUpdateDataConnectionStatus)
## USAGE

_2025-12-23: PSFalcon v2.3.0_