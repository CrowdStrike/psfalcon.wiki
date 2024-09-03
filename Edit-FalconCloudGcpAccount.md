# Edit-FalconCloudGcpAccount
## SYNOPSIS
Modify a Falcon Cloud Security GCP account
## DESCRIPTION
Requires 'CSPM registration: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|ParentId|String|GCP parent identifier||||||
|Environment|String|GCP environment||||||
|ServiceAccount|Object|GCP service account||||||
## SYNTAX
```powershell
Edit-FalconCloudGcpAccount [[-ParentId] <String>] [[-Environment] <String>] [[-ServiceAccount] <Object>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /cloud-connect-cspm-gcp/entities/account/v1
```
### falconpy
[UpdateCSPMGCPAccount](https://github.com/CrowdStrike/falconpy/wiki/cloud-connect-cspm-gcp#UpdateCSPMGCPAccount)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
