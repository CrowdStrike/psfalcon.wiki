# Edit-FalconDataProtectionApplication
## SYNOPSIS
Modify a Falcon Data Protection cloud application
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Cloud application name|||||X|
|Url|Object[]|Objects containing URL properties ('fqdn', 'path')|||||X|
|Description|String|Cloud application description|||||X|
|Id|String|Cloud application identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconDataProtectionApplication [[-Name] <String>] [[-Url] <Object[]>] [[-Description] <String>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /data-protection/entities/cloud-applications/v1
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_