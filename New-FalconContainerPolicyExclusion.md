# New-FalconContainerPolicyExclusion
## SYNOPSIS
Create Falcon Cloud Security container policy exclusions
## DESCRIPTION
Requires 'Falcon Container Image: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Condition|Hashtable[]|One or more hashtables containing "prop", "value", "description", and "ttl" values|||||X|
## SYNTAX
```powershell
New-FalconContainerPolicyExclusion [-Condition] <Hashtable[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /container-security/entities/image-assessment-policy-exclusions/v1
```
### falconpy
[UpdatePolicyExclusions](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#UpdatePolicyExclusions)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
