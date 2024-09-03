# New-FalconContainerImage
## SYNOPSIS
Create a Falcon Cloud Security base container image
## DESCRIPTION
Requires 'Falcon Container Image: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|ImageId|String|Container image identifier||||||
|ImageDigest|String|Container image digest||||||
|Registry|String|Container registry||||||
|Repository|String|Container repository||||||
|Tag|String|Container tag||||||
## SYNTAX
```powershell
New-FalconContainerImage [-ImageId] <String> [-ImageDigest] <String> [-Registry] <String> [-Repository] <String> [-Tag] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /container-security/entities/base-images/v1
```
### falconpy
[CreateBaseImagesEntities](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#CreateBaseImagesEntities)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
