# Remove-FalconDataProtectionClassification
## SYNOPSIS
Remove Falcon Data Protection classifications
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Classification identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconDataProtectionClassification [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /data-protection/entities/classifications/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_