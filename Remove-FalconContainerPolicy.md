# Remove-FalconContainerPolicy
## SYNOPSIS
Delete Image Assessment Policy by policy UUID
## DESCRIPTION
Requires 'Falcon Container Image: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Image assessment policy identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconContainerPolicy [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /container-security/entities/image-assessment-policies/v1
```
### falconpy
[DeletePolicy](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#DeletePolicy)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
