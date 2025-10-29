# Remove-FalconDataProtectionLabel
## SYNOPSIS
Remove Falcon Data Protection sensitivity labels
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Sensitivity label identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconDataProtectionLabel [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /data-protection/entities/labels/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_