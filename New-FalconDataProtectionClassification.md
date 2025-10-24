# New-FalconDataProtectionClassification
## SYNOPSIS
Create a Falcon Data Protection classification
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|InputObject|Object[]|One or more classifications to create||||X||
|Name|String|Classification name||||||
|ClassificationProperties|Object|Object containing classification properties ('content_patterns', 'evidence_duplication_enabled', 'file_types',<BR>'protection_mode', 'rules', 'scan_profiles', 'sensitivity_labels', 'web_sources')||||||
## SYNTAX
```powershell
New-FalconDataProtectionClassification [-Name] <String> [[-ClassificationProperties] <Object>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
New-FalconDataProtectionClassification -InputObject <Object[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /data-protection/entities/classifications/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_