# Remove-FalconCorrelationRule
## SYNOPSIS
Remove Falcon NGSIEM correlation rules
## DESCRIPTION
Requires 'Correlation Rules: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Correlation rule identifier (specific version)||||X|X|
|RuleId|String[]|Correlation 'rule_id' (all versions)||||||
## SYNTAX
```powershell
Remove-FalconCorrelationRule -RuleId <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Remove-FalconCorrelationRule [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /correlation-rules/entities/rule-versions/v1
DELETE /correlation-rules/entities/rules/v1
```
### falconpy
[entities_rules_delete_v1](https://github.com/CrowdStrike/falconpy/wiki/correlation-rules#entities_rules_delete_v1)<BR>[entities_rule_versions_delete_v1](https://github.com/CrowdStrike/falconpy/wiki/correlation-rules#entities_rule_versions_delete_v1)
## USAGE

_2025-09-19: PSFalcon v2.2.9_