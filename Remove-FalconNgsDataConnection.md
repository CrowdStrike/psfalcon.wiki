# Remove-FalconNgsDataConnection
## SYNOPSIS
Delete a Falcon NGSIEM data connection
## DESCRIPTION
Requires 'NGSIEM Data Connections API: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Data connection identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconNgsDataConnection [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /ngsiem/entities/connections/v1
```
## USAGE
```
Remove-FalconNgsDataConnection -Id <id>
```
_2025-12-23: PSFalcon v2.3.0_