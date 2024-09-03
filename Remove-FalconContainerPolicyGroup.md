# Remove-FalconContainerPolicyGroup
## SYNOPSIS
Remove Falcon Cloud Security container policy image groups
## DESCRIPTION
Requires 'Falcon Container Image: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Image group identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconContainerPolicyGroup [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /container-security/entities/image-assessment-policy-groups/v1
```
### falconpy
[DeletePolicyGroup](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#DeletePolicyGroup)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
