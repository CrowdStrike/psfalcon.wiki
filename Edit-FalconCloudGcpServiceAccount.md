# Edit-FalconCloudGcpServiceAccount
## SYNOPSIS
Modify a Falcon Cloud Security GCP service account
## DESCRIPTION
Requires 'CSPM registration: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|ServiceAccountId|Int32|Service account identifier||||||
|ServiceAccountCondition|Hashtable[]|Service account conditions||||||
|ProjectId|String|Project identifier||||||
|ClientId|String|Client identifier||||||
|ClientEmail|String|Client email||||||
|PrivateKeyId|String|Private key identifier||||||
|PrivateKey|String|Private key||||||
## SYNTAX
```powershell
Edit-FalconCloudGcpServiceAccount [-ServiceAccountId] <Int32> [-ServiceAccountCondition] <Hashtable[]> [-ProjectId] <String> [-ClientId] <String> [-ClientEmail] <String> [-PrivateKeyId] <String> [-PrivateKey] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /cloud-connect-cspm-gcp/entities/service-accounts/v1
```
### falconpy
[UpdateCSPMGCPServiceAccountsExt](https://github.com/CrowdStrike/falconpy/wiki/cloud-connect-cspm-gcp#UpdateCSPMGCPServiceAccountsExt)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
