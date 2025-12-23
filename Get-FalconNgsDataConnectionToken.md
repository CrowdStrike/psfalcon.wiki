# Get-FalconNgsDataConnectionToken
## SYNOPSIS
Return the ingest token for a Falcon NGSIEM data connection
## DESCRIPTION
Requires 'NGSIEM Data Connections API: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Data connection identifier||||X|X|
## SYNTAX
```powershell
Get-FalconNgsDataConnectionToken [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /ngsiem/entities/connections/token/v1
```
## USAGE

_2025-12-23: PSFalcon v2.3.0_