# Edit-FalconAsset
## SYNOPSIS
Assign criticality to an external asset within Falcon Discover
## DESCRIPTION
Requires 'Falcon Discover: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Criticality|String|Asset criticality level|||`Critical`<BR>`High`<BR>`Noncritical`<BR>`Unassigned`|||
|Comment|String|Audit log comment||||||
|Cid|String|Customer identifier|||||X|
|Id|String|External asset identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconAsset [[-Criticality] <String>] [[-Comment] <String>] [-Cid] <String> [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /fem/entities/external-assets/v1
```
### falconpy
[patch_external_assets](https://github.com/CrowdStrike/falconpy/wiki/exposure-management#patch_external_assets)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
