# Get-FalconFileVantageContent
## SYNOPSIS
Retrieve content recorded in a Falcon FileVantage change
## DESCRIPTION
Requires 'Falcon FileVantage Content: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|FileVantage change identifier||||X|X|
## SYNTAX
```powershell
Get-FalconFileVantageContent [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /filevantage/entities/change-content/v1
```
### falconpy
[getContents](https://github.com/CrowdStrike/falconpy/wiki/filevantage#getContents)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
