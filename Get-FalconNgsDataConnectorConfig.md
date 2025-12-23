# Get-FalconNgsDataConnectorConfig
## SYNOPSIS
List configurations for a Falcon NGSIEM data connector
## DESCRIPTION
Requires 'NGSIEM Data Connections API: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Data connector identifier||||X|X|
## SYNTAX
```powershell
Get-FalconNgsDataConnectorConfig [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /ngsiem/entities/connectors/configs/v1
```
## USAGE

_2025-12-23: PSFalcon v2.3.0_