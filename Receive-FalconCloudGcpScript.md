# Receive-FalconCloudGcpScript
## SYNOPSIS
Download a Bash script which grants Falcon Cloud Security access using Google Cloud Shell
## DESCRIPTION
Requires 'CSPM registration: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|GCP resource identifier||||X|X|
|ParentType|String|GCP hierarchy parent type|||`Folder`<BR>`Organization`<BR>`Project`||X|
|Path|String|Destination path||||||
|Force|Switch|Overwrite an existing file when present||||||
## SYNTAX
```powershell
Receive-FalconCloudGcpScript [[-Id] <String[]>] [[-ParentType] <String>] [-Path] <String> [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cloud-connect-cspm-gcp/entities/user-scripts-download/v1
```
### falconpy
[GetCSPMGCPUserScriptsAttachment](https://github.com/CrowdStrike/falconpy/wiki/cloud-connect-cspm-gcp#GetCSPMGCPUserScriptsAttachment)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
