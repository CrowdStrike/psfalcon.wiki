# New-FalconContainerPolicy
## SYNOPSIS
Create a Falcon Cloud Security container policy
## DESCRIPTION
Requires 'Falcon Container Image: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Policy name||||||
|Description|String|Policy description||||||
## SYNTAX
```powershell
New-FalconContainerPolicy [-Name] <String> [-Description] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /container-security/entities/image-assessment-policies/v1
```
### falconpy
[CreatePolicies](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#CreatePolicies)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
