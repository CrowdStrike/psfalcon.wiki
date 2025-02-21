# Get-FalconSensorTag
## SYNOPSIS
Display SensorGroupingTags assigned to hosts
## DESCRIPTION
Returns 'cid', 'device_id', and any SensorGroupingTags listed under 'tags' within a 'Get-FalconHost' result.

Requires 'Hosts: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Host identifier||||X|X|
## SYNTAX
```powershell
Get-FalconSensorTag [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## USAGE
### Retrieving Sensor grouping tags
```powershell
Get-FalconSensorTag -Id <id>, <id>
```

_2025-02-21: PSFalcon v2.2.7_
