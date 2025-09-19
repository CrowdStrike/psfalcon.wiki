# Edit-FalconAsset
## SYNOPSIS
Assign criticality to an external asset within Falcon Discover
## DESCRIPTION
Requires 'Assets: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Criticality|String|Asset criticality level|||`Critical`<BR>`High`<BR>`Noncritical`<BR>`Unassigned`|||
|Description|String|Asset criticality description||||||
|Triage|Object|Triage||||||
|Cid|String|Customer identifier|||||X|
|Id|String|External asset identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconAsset [[-Criticality] <String>] [[-Description] <String>] [[-Triage] <Object>] [-Cid] <String> [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /fem/entities/external-assets/v1
```
### falconpy
[patch_external_assets](https://github.com/CrowdStrike/falconpy/wiki/exposure-management#patch_external_assets)
## USAGE

_2025-09-19: PSFalcon v2.2.9_