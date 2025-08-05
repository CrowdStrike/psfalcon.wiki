# Get-FalconContentVersion
## SYNOPSIS
List Content Update versions available for policy pinning
## DESCRIPTION
Requires 'Content Update Policies: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Category|String|Content category|||`rapid_response_al_bl_listing`<BR>`sensor_operations`<BR>`system_critical`<BR>`vulnerability_management`|||
|Sort|String|Property and direction to sort results|||`deployed_timestamp.asc`<BR>`deployed_timestamp.desc`|||
## SYNTAX
```powershell
Get-FalconContentVersion [-Category] <String> [[-Sort] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /policy/queries/content-update-pin-versions/v1
```
### falconpy
[queryPinnableContentVersions](https://github.com/CrowdStrike/falconpy/wiki/policy#queryPinnableContentVersions)
## USAGE

_2025-08-05: PSFalcon v2.2.9_
