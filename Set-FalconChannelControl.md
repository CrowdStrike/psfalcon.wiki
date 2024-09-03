# Set-FalconChannelControl
## SYNOPSIS
Configure Falcon channel file update control settings
## DESCRIPTION
Requires 'Channel File Control Settings: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Type|String|Channel file type|||`sensor_operations`<BR>`rapid_response_content`||X|
|Cadence|String|Channel file delivery cadence|||`early_access`<BR>`general_availability`<BR>`pause`||X|
## SYNTAX
```powershell
Set-FalconChannelControl [-Type] <String> [-Cadence] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /delivery-settings/entities/delivery-settings/v1
```
### falconpy
[PostDeliverySettings](https://github.com/CrowdStrike/falconpy/wiki/delivery-settings#PostDeliverySettings)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
