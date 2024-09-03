# Edit-FalconCloudAwsAccount
## SYNOPSIS
Modify a Falcon Cloud Security AWS account
## DESCRIPTION
Requires 'CSPM registration: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|AccountId|String|AWS account identifier|||||X|
|CloudtrailRegion|String|AWS region where the account resides|||||X|
|IamRoleArn|String|AWS IAM role ARNs|||||X|
|BehaviorAssessmentEnabled|Boolean|Enable behavior assessment for account|||||X|
|SensorManagementEnabled|Boolean|Enable sensor management for account|||||X|
|RemediationRegion|String|Region where remediation occurs|||||X|
|RemediationTouAccepted|String|Remediation terms-of-use acceptance date|||||X|
|Environment|String|Environment|||||X|
|TargetOu|String[]|Target OU|||||X|
|DspmEnabled|Boolean|DSPM enabled|||||X|
|DspmRole|String|DSPM role ARN|||||X|
## SYNTAX
```powershell
Edit-FalconCloudAwsAccount [-AccountId] <String> [[-CloudtrailRegion] <String>] [[-IamRoleArn] <String>] [[-BehaviorAssessmentEnabled] <Boolean>] [[-SensorManagementEnabled] <Boolean>] [[-RemediationRegion] <String>] [[-RemediationTouAccepted] <String>] [[-Environment] <String>] [[-TargetOu] <String[]>] [[-DspmEnabled] <Boolean>] [[-DspmRole] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /cloud-connect-cspm-aws/entities/account/v1
```
### falconpy
[PatchCSPMAwsAccount](https://github.com/CrowdStrike/falconpy/wiki/cspm-registration#PatchCSPMAwsAccount)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
