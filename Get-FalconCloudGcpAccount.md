# Get-FalconCloudGcpAccount
## SYNOPSIS
Search for Falcon Cloud Security GCP accounts
## DESCRIPTION
Requires 'CSPM registration: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|GCP resource identifier||||||
|ParentType|String|GCP hierarchy parent type|||`Folder`<BR>`Organization`<BR>`Project`|||
|ScanType|String|Scan type|||`dry`<BR>`full`|||
|Status|String|Account status|||`operational`<BR>`provisioned`|||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request [default: 100]||||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconCloudGcpAccount [[-Id] <String[]>] [[-ParentType] <String>] [[-ScanType] <String>] [[-Status] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cloud-connect-cspm-gcp/entities/account/v1
```
### falconpy
[GetCSPMCGPAccount](https://github.com/CrowdStrike/falconpy/wiki/cloud-connect-cspm-gcp#GetCSPMCGPAccount)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
