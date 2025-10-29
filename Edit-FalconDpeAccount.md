# Edit-FalconDataProtectionAccount
## SYNOPSIS
Modify a Falcon Data Protection enterprise account
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Enterprise account name|||||X|
|Domain|String[]|Domain names|||||X|
|ApplicationGroupId|String|Application group identifier|||||X|
|PluginConfigId|String|Plugin configuration identifier|||||X|
|Id|String|Enterprise account identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconDataProtectionAccount [[-Name] <String>] [[-Domain] <String[]>] [[-ApplicationGroupId] <String>] [[-PluginConfigId] <String>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /data-protection/entities/enterprise-accounts/v1
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_