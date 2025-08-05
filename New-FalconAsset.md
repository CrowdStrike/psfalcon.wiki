# New-FalconAsset
## SYNOPSIS
Add external assets to Falcon Discover
## DESCRIPTION
Requires 'Falcon Discover: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Asset|Object|An object containing asset properties||||||
|SubsidiaryId|String|Subsidiary identifier||||||
## SYNTAX
```powershell
New-FalconAsset [-Asset] <Object> [[-SubsidiaryId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /fem/entities/external-asset-inventory/v1
```
### falconpy
[post_external_assets_inventory_v1](https://github.com/CrowdStrike/falconpy/wiki/exposure-management#post_external_assets_inventory_v1)
## USAGE

_2025-08-05: PSFalcon v2.2.9_
