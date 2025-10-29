# Remove-FalconDataProtectionLocation
## SYNOPSIS
Remove Falcon Data Protection web locations
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Web location identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconDataProtectionLocation [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /data-protection/entities/web-locations/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_