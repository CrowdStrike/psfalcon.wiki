# Get-FalconNgsCaseTemplate
## SYNOPSIS
Search for Falcon NGSIEM case templates
## DESCRIPTION
Requires 'Case Templates: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Case template identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`created_by.username`<BR>`created_timestamp`<BR>`fields.name`<BR>`sla.name`<BR>`updated_by.username`<BR>`updated_timestamp`||||||
|Limit|Int32|Maximum number of results per request||||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconNgsCaseTemplate [[-Filter] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconNgsCaseTemplate -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /casemgmt/entities/templates/v1
GET /casemgmt/queries/templates/v1
```
### falconpy
[queries_templates_get_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#queries_templates_get_v1)<BR>[entities_templates_get_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#entities_templates_get_v1)
## USAGE
### Search for case templates
```powershell
Get-FalconNgsCaseTemplate -Filter "created_timestamp:>'2025-06-30'+sla.name:~'Medium Severity SLA'"
```
### Retrieve detailed information using case template identifiers
```powershell
Get-FalconNgsCaseTemplate -Id <id>,<id>
```
_2025-09-26: PSFalcon v2.2.9_
