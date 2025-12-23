# Reset-FalconNgsDataConnectionToken
## SYNOPSIS
Regenerate the ingest token for a Falcon NGSIEM data connection
## DESCRIPTION
Requires 'NGSIEM Data Connections API: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Data connection identifier||||X|X|
## SYNTAX
```powershell
Reset-FalconNgsDataConnectionToken [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /ngsiem/entities/connections/token/v1
```
## USAGE
```
Reset-FalconNgsDataConnectionToken -Id <id>
```
_2025-12-23: PSFalcon v2.3.0_