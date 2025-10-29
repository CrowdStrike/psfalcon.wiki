# Remove-FalconDataProtectionApplication
## SYNOPSIS
Remove Falcon Data Protection cloud applications
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Cloud application identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconDataProtectionApplication [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /data-protection/entities/cloud-applications/v1
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_