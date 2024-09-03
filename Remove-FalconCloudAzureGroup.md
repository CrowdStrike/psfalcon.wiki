# Remove-FalconCloudAzureGroup
## SYNOPSIS
Remove Falcon Cloud Security Azure management groups
## DESCRIPTION
Requires 'CSPM registration: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|TenantId|String[]|Azure tenant identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconCloudAzureGroup [[-TenantId] <String[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /cloud-connect-cspm-azure/entities/management-group/v1
```
### falconpy
[DeleteCSPMAzureManagementGroup](https://github.com/CrowdStrike/falconpy/wiki/cspm-registration#DeleteCSPMAzureManagementGroup)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
