# New-FalconSnapshotAwsAccount
## SYNOPSIS
Add an AWS account for Falcon Cloud Security snapshot scanning
## DESCRIPTION
Requires 'Snapshot: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|AccountNumber|String|AWS account number|||||X|
|BatchRegion|Object[]|Object(s) containing 'region', 'job_queue', and 'job_definition_name'|||||X|
|IamExternalId|String|AWS IAM external identifier|||||X|
|IamRoleArn|String|AWS IAM role ARN|||||X|
|KmsAlias|String|AWS KMS alias|||||X|
|ProcessingAccount|String|AWS processing account|||||X|
## SYNTAX
```powershell
New-FalconSnapshotAwsAccount [[-AccountNumber] <String>] [[-BatchRegion] <Object[]>] [[-IamExternalId] <String>] [[-IamRoleArn] <String>] [[-KmsAlias] <String>] [[-ProcessingAccount] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /snapshots/entities/accounts/v1
```
### falconpy
[RegisterCspmSnapshotAccount](https://github.com/CrowdStrike/falconpy/wiki/cloud-snapshots#RegisterCspmSnapshotAccount)
## USAGE

_2024-12-19: PSFalcon v2.2.8_
