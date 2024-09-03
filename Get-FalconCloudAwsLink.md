# Get-FalconCloudAwsLink
## SYNOPSIS
Retrieve a URL to grant Falcon Cloud Security access in AWS
## DESCRIPTION
Once logging in to the provided link using your AWS administrator credentials, use the 'Create Stack' button to
grant access.

Requires 'CSPM registration: Read'.
## SYNTAX
```powershell
Get-FalconCloudAwsLink [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cloud-connect-cspm-aws/entities/console-setup-urls/v1
```
### falconpy
[GetCSPMAwsConsoleSetupURLs](https://github.com/CrowdStrike/falconpy/wiki/cspm-registration#GetCSPMAwsConsoleSetupURLs)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
