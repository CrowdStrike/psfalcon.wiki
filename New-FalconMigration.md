# New-FalconMigration
## SYNOPSIS
Create a Falcon host migration job
## DESCRIPTION
Requires 'Host Migration: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Migration job name||||||
|Cid|String|Target customer identifier||||||
|Id|String[]|Host identifier||||||
## SYNTAX
```powershell
New-FalconMigration [-Name] <String> [[-Cid] <String>] [[-Id] <String[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /host-migration/entities/migrations/v1
```
### falconpy
[CreateMigrationV1](https://github.com/CrowdStrike/falconpy/wiki/host-migration#CreateMigrationV1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
