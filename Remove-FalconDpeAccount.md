# Remove-FalconDataProtectionAccount
## SYNOPSIS
Remove Falcon Data Protection enterprise accounts
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Enterprise account identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconDataProtectionAccount [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /data-protection/entities/enterprise-accounts/v1
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_