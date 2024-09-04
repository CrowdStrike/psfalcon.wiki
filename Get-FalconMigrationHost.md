# Get-FalconMigrationHost
## SYNOPSIS
Search for hosts in a Falcon host migration job
## DESCRIPTION
Requires 'Host Migration: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Host identifier||||X|X|
|JobId|String|Host migration job identifier||||||
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`hostgroups`<BR>`hostname`<BR>`status`<BR>`host_migration_id`<BR>`id`<BR>`created_time`<BR>`groups`<BR>`static_host_groups`<BR>`target_cid`<BR>`source_cid`<BR>`migration_id`||||||
|Sort|String|Property and direction to sort results|||`id\|asc`<BR>`id\|desc`<BR>`created_time\|asc`<BR>`created_time\|desc`<BR>`groups\|asc`<BR>`groups\|desc`<BR>`static_host_groups\|asc`<BR>`static_host_groups\|desc`<BR>`target_cid\|asc`<BR>`target_cid\|desc`<BR>`source_cid\|asc`<BR>`source_cid\|desc`<BR>`migration_id\|asc`<BR>`migration_id\|desc`<BR>`hostgroups\|asc`<BR>`hostgroups\|desc`<BR>`hostname\|asc`<BR>`hostname\|desc`<BR>`status\|asc`<BR>`status\|desc`<BR>`host_migration_id\|asc`<BR>`host_migration_id\|desc`|||
|Limit|Int32|Maximum number of results per request|`1`|`10000`||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconMigrationHost [-JobId] <String> [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconMigrationHost -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /host-migration/queries/host-migrations/v1
POST /host-migration/entities/host-migrations/GET/v1
```
### falconpy
[GetHostMigrationIDsV1](https://github.com/CrowdStrike/falconpy/wiki/host-migration#GetHostMigrationIDsV1)<BR>[GetHostMigrationsV1](https://github.com/CrowdStrike/falconpy/wiki/host-migration#GetHostMigrationsV1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
