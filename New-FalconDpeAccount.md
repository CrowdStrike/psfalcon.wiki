# New-FalconDataProtectionAccount
## SYNOPSIS
Create a Falcon Data Protection enterprise account
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Enterprise account name|||||X|
|Domain|String[]|Domain names|||||X|
|ApplicationGroupId|String|Application group identifier|||||X|
|PluginConfigId|String|Plugin configuration identifier|||||X|
## SYNTAX
```powershell
New-FalconDataProtectionAccount [-Name] <String> [-Domain] <String[]> [[-ApplicationGroupId] <String>] [[-PluginConfigId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /data-protection/entities/enterprise-accounts/v1
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_