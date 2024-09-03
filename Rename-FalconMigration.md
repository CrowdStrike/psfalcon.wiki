# Rename-FalconMigration
## SYNOPSIS
Rename a Falcon host migration job
## DESCRIPTION
Requires 'Host Migration: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Host migration job name||||||
|Id|String|Host migration job identifier||||X|X|
## SYNTAX
```powershell
Rename-FalconMigration [-Name] <String> [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /host-migration/entities/migrations-actions/v1
```
### falconpy
[MigrationsActionsV1](https://github.com/CrowdStrike/falconpy/wiki/host-migration#MigrationsActionsV1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
