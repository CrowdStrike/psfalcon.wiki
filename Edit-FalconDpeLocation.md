# Edit-FalconDataProtectionLocation
## SYNOPSIS
Modify a Falcon Data Protection web location
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|ApplicationId|String|Application identifier|||||X|
|Name|String|Web location name|||||X|
|LocationType|String|Web location type|||||X|
|EnterpriseAccountId|String|Enterprise account identifier|||||X|
|ProviderLocationId|String|Provider location identifier|||||X|
|ProviderLocationName|String|Provider location name|||||X|
|Id|String|Web location identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconDataProtectionLocation [[-ApplicationId] <String>] [[-Name] <String>] [[-LocationType] <String>] [[-EnterpriseAccountId] <String>] [[-ProviderLocationId] <String>] [[-ProviderLocationName] <String>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /data-protection/entities/web-locations/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_