# Edit-FalconCertificateExclusion
## SYNOPSIS
Modify a certificate-based Machine Learning exclusion
## DESCRIPTION
Requires 'Machine Learning exclusions: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Exclusion name|||||X|
|Description|String|Exclusion description|||||X|
|Status|String|Exclusion status|||||X|
|Certificate|Object|Apply to all hosts in environment|||||X|
|AppliedGlobally|Boolean|Exclusion should be applied to all hosts|||||X|
|Cid|String[]||||||X|
|GroupId|String[]|Host group identifier|||||X|
|Comment|String|Audit log comment|||||X|
|Id|String|Exclusion identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconCertificateExclusion [[-Name] <String>] [[-Description] <String>] [[-Status] <String>] [[-Certificate] <Object>] [[-AppliedGlobally] <Boolean>] [[-Cid] <String[]>] [[-GroupId] <String[]>] [[-Comment] <String>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /exclusions/entities/cert-based-exclusions/v1
```
### falconpy
[cb_exclusions_update_v1](https://github.com/CrowdStrike/falconpy/wiki/exclusions#cb_exclusions_update_v1)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
