# Get-FalconCloudSchedule
## SYNOPSIS
Retrieve detailed information about Falcon Cloud Security schedules
## DESCRIPTION
Requires 'CSPM registration: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|CloudPlatform|String[]|Cloud platform|||`aws`<BR>`azure`<BR>`gcp`|X|X|
## SYNTAX
```powershell
Get-FalconCloudSchedule [-CloudPlatform] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /settings/scan-schedule/v1
```
### falconpy
[GetCSPMScanSchedule](https://github.com/CrowdStrike/falconpy/wiki/cspm-registration#GetCSPMScanSchedule)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
