# Get-FalconCloudGcpServiceAccount
## SYNOPSIS
Retrieve service account and email information for a Falcon Cloud Security GCP service account
## DESCRIPTION
Requires 'CSPM registration: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|GCP service account identifier||||X|X|
## SYNTAX
```powershell
Get-FalconCloudGcpServiceAccount [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cloud-connect-cspm-gcp/entities/service-accounts/v1
```
### falconpy
[GetCSPMGCPServiceAccountsExt](https://github.com/CrowdStrike/falconpy/wiki/cloud-connect-cspm-gcp#GetCSPMGCPServiceAccountsExt)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
