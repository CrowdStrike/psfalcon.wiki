# New-FalconNgsCaseSla
## SYNOPSIS
Create a Falcon NGSIEM case SLA
## DESCRIPTION
Requires 'Case Templates: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|SLA name|||||X|
|Description|String|SLA description|||||X|
|Goal|Object[]|Objects containing 'goals' properties ('duration_seconds', 'escalation_policy', 'type')|||||X|
## SYNTAX
```powershell
New-FalconNgsCaseSla [-Name] <String> [[-Description] <String>] [[-Goal] <Object[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /casemgmt/entities/slas/v1
```
### falconpy
[entities_slas_post_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#entities_slas_post_v1)
## USAGE

_2025-08-25: PSFalcon v2.2.9_
