# New-FalconCloudGcpAccount
## SYNOPSIS
Create a Falcon Cloud Security GCP account
## DESCRIPTION
Requires 'CSPM registration: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|ParentId|String|Parent identifier||||||
|ParentType|String|Parent type||||||
|ServiceAccountId|Int32|Service account identifier||||||
|ServiceAccountCondition|Hashtable[]|Service account conditions||||||
|ProjectId|String|Project identifier||||||
|ClientId|String|Client identifier||||||
|ClientEmail|String|Client email||||||
|PrivateKeyId|String|Private key identifier||||||
|PrivateKey|String|Private key||||||
## SYNTAX
```powershell
New-FalconCloudGcpAccount [[-ParentId] <String>] [[-ParentType] <String>] [[-ServiceAccountId] <Int32>] [[-ServiceAccountCondition] <Hashtable[]>] [[-ProjectId] <String>] [[-ClientId] <String>] [[-ClientEmail] <String>] [[-PrivateKeyId] <String>] [[-PrivateKey] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /cloud-connect-cspm-gcp/entities/account/v2
```
### falconpy
[ConnectCSPMGCPAccount](https://github.com/CrowdStrike/falconpy/wiki/cloud-connect-cspm-gcp#ConnectCSPMGCPAccount)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
