# New-FalconDataProtectionApplication
## SYNOPSIS
Create a Falcon Data Protection cloud application
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Cloud application name|||||X|
|Url|Object[]|Objects containing URL properties ('fqdn', 'path')|||||X|
|Description|String|Cloud application description|||||X|
## SYNTAX
```powershell
New-FalconDataProtectionApplication [-Name] <String> [-Url] <Object[]> [[-Description] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /data-protection/entities/cloud-applications/v1
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_