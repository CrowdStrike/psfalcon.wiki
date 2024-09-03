# Remove-FalconCertificateExclusion
## SYNOPSIS
Remove certificate-based Machine Learning exclusions
## DESCRIPTION
Requires 'Machine Learning exclusions: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Comment|String|Audit log comment||||||
|Id|String[]|Exclusion identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconCertificateExclusion [[-Comment] <String>] [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /exclusions/entities/cert-based-exclusions/v1
```
### falconpy
[cb_exclusions_delete_v1](https://github.com/CrowdStrike/falconpy/wiki/exclusions#cb_exclusions_delete_v1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
