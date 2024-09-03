# Get-FalconMigrationCid
## SYNOPSIS
Search for available Falcon host migration destination CIDs
## DESCRIPTION
Requires 'Host Migration: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Host identifier||||X|X|
## SYNTAX
```powershell
Get-FalconMigrationCid [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /host-migration/entities/migration-destinations/GET/v1
```
### falconpy
[GetMigrationDestinationsV1](https://github.com/CrowdStrike/falconpy/wiki/host-migration#GetMigrationDestinationsV1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
