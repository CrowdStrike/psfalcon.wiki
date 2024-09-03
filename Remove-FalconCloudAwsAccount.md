# Remove-FalconCloudAwsAccount
## SYNOPSIS
Remove Falcon Cloud Security AWS accounts
## DESCRIPTION
Requires 'CSPM registration: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|AWS account identifier||||X|X|
|OrganizationId|String[]|AWS organization identifier||||||
## SYNTAX
```powershell
Remove-FalconCloudAwsAccount [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Remove-FalconCloudAwsAccount -OrganizationId <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /cloud-connect-cspm-aws/entities/account/v1
```
### falconpy
[DeleteCSPMAwsAccount](https://github.com/CrowdStrike/falconpy/wiki/cspm-registration#DeleteCSPMAwsAccount)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
