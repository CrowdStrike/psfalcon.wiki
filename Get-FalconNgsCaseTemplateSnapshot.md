# Get-FalconNgsCaseTemplateSnapshot
## SYNOPSIS
Search for Falcon NGSIEM case template snapshots
## DESCRIPTION
Requires 'Case Templates: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Case template snapshot identifier||||X|X|
|TemplateId|String[]|Template identifiers to return the latest snapshot||||||
|Version|Int32[]|Retrieve a specific template version, or provide zero to return the latest snapshot||||||
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`channels.recipients`<BR>`channels.type`<BR>`created_by.username`<BR>`created_timestamp`<BR>`name`<BR>`updated_by.username`<BR>`updated_timestamp`||||||
|Limit|Int32|Maximum number of results per request||||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconNgsCaseTemplateSnapshot [[-Filter] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconNgsCaseTemplateSnapshot -Id <String[]> [[-TemplateId] <String[]>] [[-Version] <Int32[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /casemgmt/entities/template-snapshots/v1
GET /casemgmt/queries/template-snapshots/v1
```
### falconpy
[queries_template_snapshots_get_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#queries_template_snapshots_get_v1)<BR>[entities_template_snapshots_get_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#entities_template_snapshots_get_v1)
## USAGE
### Search for case template snapshots
```powershell
Get-FalconNgsCaseTemplateSnapshot -Filter "updated_timestamp:>'2025-06-20'+version:'3'"
```
### Retrieve detailed information using case template snapshot identifiers
```powershell
Get-FalconNgsCaseTemplateSnapshot -Id <id>,<id>
```
_2025-09-26: PSFalcon v2.2.9_
