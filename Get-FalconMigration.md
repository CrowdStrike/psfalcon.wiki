# Get-FalconMigration
## SYNOPSIS
Search for Falcon host migration jobs
## DESCRIPTION
Requires 'Host Migration: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Falcon host migration job identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`created_time`<BR>`name`<BR>`id`<BR>`migration_id`<BR>`target_cid`<BR>`status`<BR>`migration_status`<BR>`created_by`||||||
|Sort|String|Property and direction to sort results|||`created_by\|asc`<BR>`created_by\|desc`<BR>`created_time\|asc`<BR>`created_time\|desc`<BR>`id\|asc`<BR>`id\|desc`<BR>`migration_id\|asc`<BR>`migration_id\|desc`<BR>`migration_status\|asc`<BR>`migration_status\|desc`<BR>`name\|asc`<BR>`name\|desc`<BR>`status\|asc`<BR>`status\|desc`<BR>`target_cid\|asc`<BR>`target_cid\|desc`|||
|Limit|Int32|Maximum number of results per request|`1`|`10000`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconMigration [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconMigration -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /host-migration/entities/migrations/v1
GET /host-migration/queries/migrations/v1
```
### falconpy
[GetMigrationIDsV1](https://github.com/CrowdStrike/falconpy/wiki/host-migration#GetMigrationIDsV1)<BR>[GetMigrationsV1](https://github.com/CrowdStrike/falconpy/wiki/host-migration#GetMigrationsV1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
