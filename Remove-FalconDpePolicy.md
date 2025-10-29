# Remove-FalconDataProtectionPolicy
## SYNOPSIS
Remove Falcon Data Protection policies
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|PlatformName|String|Operating system|||`win`<BR>`mac`||X|
|Id|String[]|Policy identifier|||||X|
## SYNTAX
```powershell
Remove-FalconDataProtectionPolicy [-PlatformName] <String> [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /data-protection/entities/policies/v2
```
## USAGE
### Remove a policy
*NOTE*: Policies must be disabled before they can be removed.
```powershell
$Policy = Get-FalconDataProtectionPolicy -PlatformName win -Filter "name:'my_policy'" -Detailed
$Policy.is_enabled = $false
$Policy | Edit-FalconDataProtectionPolicy | Remove-FalconDataProtectionPolicy
```
_See [Edit-FalconDataProtectionPolicy](#Edit-FalconDataProtectionPolicy)_.

_2025-10-24: PSFalcon v2.3.0_