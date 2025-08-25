# Edit-FalconNgsCaseSla
## SYNOPSIS
Modify a Falcon NGSIEM case SLA
## DESCRIPTION
Requires 'Case Templates: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|SLA name|||||X|
|Description|String|SLA description|||||X|
|Goal|Object[]|Objects containing 'goals' properties ('duration_seconds', 'escalation_policy', 'type')|||||X|
|Id|String|SLA identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconNgsCaseSla [[-Name] <String>] [[-Description] <String>] [[-Goal] <Object[]>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /casemgmt/entities/slas/v1
```
### falconpy
[entities_slas_patch_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#entities_slas_patch_v1)
## USAGE

_2025-08-25: PSFalcon v2.2.9_
