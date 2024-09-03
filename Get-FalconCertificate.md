# Get-FalconCertificate
## SYNOPSIS
Retrieve certificate signing information for a file
## DESCRIPTION
Requires 'Machine Learning exclusions: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Certificate identifier||||X|X|
## SYNTAX
```powershell
Get-FalconCertificate [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /exclusions/entities/certificates/v1
```
### falconpy
[certificates_get_v1](https://github.com/CrowdStrike/falconpy/wiki/exclusions#certificates_get_v1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
