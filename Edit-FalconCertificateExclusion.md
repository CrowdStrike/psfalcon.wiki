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
|Certificate|Object|Certificate detail ('issuer', 'serial', 'subject', 'thumbprint', 'valid_from', 'valid_to')|||||X|
|AppliedGlobally|Boolean|Apply to all hosts in environment|||||X|
|MemberCid|String[]|Member CIDs, used when in a Flight Control environment|||||X|
|GroupId|String[]|Host group identifier|||||X|
|Comment|String|Audit log comment|||||X|
|Id|String|Exclusion identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconCertificateExclusion [[-Name] <String>] [[-Description] <String>] [[-Status] <String>] [[-Certificate] <Object>] [[-AppliedGlobally] <Boolean>] [[-MemberCid] <String[]>] [[-GroupId] <String[]>] [[-Comment] <String>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /exclusions/entities/cert-based-exclusions/v1
```
### falconpy
[cb_exclusions_update_v1](https://github.com/CrowdStrike/falconpy/wiki/exclusions#cb_exclusions_update_v1)
## USAGE

_2025-09-19: PSFalcon v2.2.9_