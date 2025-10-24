# Get-FalconDataProtectionClassification
## SYNOPSIS
Search for Falcon Data Protection classifications
## DESCRIPTION
Requires 'Data Protection: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Classification identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`created_at`<BR>`created_by`<BR>`modified_at`<BR>`modified_by`<BR>`name`<BR>`properties.content_patterns`<BR>`properties.evidence_duplication_enabled`<BR>`properties.file_types`<BR>`properties.protection_mode`<BR>`properties.sensitivity_labels`<BR>`properties.web_sources`||||||
|Sort|String|Property and direction to sort results|||`created_at\|asc`<BR>`created_at\|desc`<BR>`modified_at\|asc`<BR>`modified_at\|desc`<BR>`name\|asc`<BR>`name\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconDataProtectionClassification [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconDataProtectionClassification -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /data-protection/entities/classifications/v2
GET /data-protection/queries/classifications/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_