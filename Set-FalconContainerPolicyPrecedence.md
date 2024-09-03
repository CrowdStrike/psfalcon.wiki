# Set-FalconContainerPolicyPrecedence
## SYNOPSIS
Set Falcon Cloud Security container image assessment policy precedence
## DESCRIPTION
All policy identifiers must be supplied in order to define policy precedence.

Requires 'Falcon Container Image: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Policy identifiers in desired precedence order||||||
## SYNTAX
```powershell
Set-FalconContainerPolicyPrecedence [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /container-security/entities/image-assessment-policy-precedence/v1
```
### falconpy
[UpdatePolicyPrecedence](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#UpdatePolicyPrecedence)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
