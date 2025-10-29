# Edit-FalconDataProtectionClassification
## SYNOPSIS
Modify a Falcon Data Protection classification
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Classification name|||||X|
|ClassificationProperties|Object|Object containing classification properties ('content_patterns', 'evidence_duplication_enabled', 'file_types',<BR>'protection_mode', 'rules', 'scan_profiles', 'sensitivity_labels', 'web_sources')|||||X|
|Id|String|Classification identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconDataProtectionClassification [[-Name] <String>] [[-ClassificationProperties] <Object>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /data-protection/entities/classifications/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_