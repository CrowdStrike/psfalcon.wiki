# New-FalconSnapshotScan
## SYNOPSIS
Initiate a Falcon Cloud Security snapshot scan
## DESCRIPTION
Requires 'Snapshot: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|CloudProvider|String|Cloud provider|||||X|
|Region|String|Cloud region|||||X|
|AccountId|String|Account identifier|||||X|
|Id|String|Asset identifier|||||X|
## SYNTAX
```powershell
New-FalconSnapshotScan [-CloudProvider] <String> [-Region] <String> [-AccountId] <String> [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /snapshots/entities/deployments/v1
```
### falconpy
[CreateDeploymentEntity](https://github.com/CrowdStrike/falconpy/wiki/cloud-snapshots#CreateDeploymentEntity)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
