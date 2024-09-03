# Get-FalconConfigAssessmentRule
## SYNOPSIS
Retrieve configuration assessment rule details
## DESCRIPTION
Requires 'Configuration Assessment: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Configuration assessment rule identifier||||X|X|
## SYNTAX
```powershell
Get-FalconConfigAssessmentRule [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /configuration-assessment/entities/rule-details/v1
```
### falconpy
[getRuleDetails](https://github.com/CrowdStrike/falconpy/wiki/configuration-assessment#getRuleDetails)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
