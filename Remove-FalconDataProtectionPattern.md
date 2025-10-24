# Remove-FalconDataProtectionPattern
## SYNOPSIS
Remove Falcon Data Protection content patterns
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Content pattern identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconDataProtectionPattern [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /data-protection/entities/content-patterns/v1
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_