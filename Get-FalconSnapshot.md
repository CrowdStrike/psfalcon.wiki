# Get-FalconSnapshot
## SYNOPSIS
Search for Falcon Cloud Security snapshots
## DESCRIPTION
Requires 'Snapshot: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Falcon Cloud Security snapshot identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`account_id`<BR>`asset_identifier`<BR>`cloud_provider`<BR>`region`<BR>`status`||||||
|Sort|String|Property and direction to sort results|||`account_id.asc`<BR>`account_id.desc`<BR>`asset_identifier.asc`<BR>`asset_identifier.desc`<BR>`cloud_provider.asc`<BR>`cloud_provider.desc`<BR>`instance_type.asc`<BR>`instance_type.desc`<BR>`last_updated_timestamp.asc`<BR>`last_updated_timestamp.desc`<BR>`region.asc`<BR>`region.desc`<BR>`status.asc`<BR>`status.desc`|||
|Limit|Int32|Maximum number of results per request||||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconSnapshot [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconSnapshot [-Id <String[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /snapshots/combined/deployments/v1
GET /snapshots/entities/deployments/v1
```
### falconpy
[ReadDeploymentsCombined](https://github.com/CrowdStrike/falconpy/wiki/cloud-snapshots#ReadDeploymentsCombined)<BR>[ReadDeploymentsEntities](https://github.com/CrowdStrike/falconpy/wiki/cloud-snapshots#ReadDeploymentsEntities)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
