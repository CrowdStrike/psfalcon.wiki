# Invoke-FalconCloudGcpHealthCheck
## SYNOPSIS
Perform a synchronous health check for a Falcon Cloud Security GCP parent account
## DESCRIPTION
Requires 'CSPM registration: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|ParentId|String|GCP parent account identifier||||||
## SYNTAX
```powershell
Invoke-FalconCloudGcpHealthCheck [[-ParentId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /cloud-connect-cspm-gcp/entities/account/validate/v1
```
### falconpy
[GetCSPMGCPValidateAccountsExt](https://github.com/CrowdStrike/falconpy/wiki/cloud-connect-cspm-gcp#GetCSPMGCPValidateAccountsExt)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
