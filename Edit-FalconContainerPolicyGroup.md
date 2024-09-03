# Edit-FalconContainerPolicyGroup
## SYNOPSIS
Modify Falcon Cloud Security container policy image groups
## DESCRIPTION
Requires 'Falcon Container Image: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Image group identifier|||||X|
|Name|String|Image group name|||||X|
|Condition|Hashtable[]|One or more hashtables containing policy image group "prop" and "value" conditions|||||X|
|Description|String|Image group description|||||X|
## SYNTAX
```powershell
Edit-FalconContainerPolicyGroup [-Id] <String> [[-Name] <String>] [[-Condition] <Hashtable[]>] [[-Description] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /container-security/entities/image-assessment-policy-groups/v1
```
### falconpy
[UpdatePolicyGroups](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#UpdatePolicyGroups)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
