# Remove-FalconCloudGcpAccount
## SYNOPSIS
Remove Falcon Cloud Security GCP accounts
## DESCRIPTION
Requires 'CSPM registration: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|GCP resource identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconCloudGcpAccount [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /cloud-connect-cspm-gcp/entities/account/v1
```
### falconpy
[DeleteCSPMGCPAccount](https://github.com/CrowdStrike/falconpy/wiki/cloud-connect-cspm-gcp#DeleteCSPMGCPAccount)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
