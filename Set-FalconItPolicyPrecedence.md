# Set-FalconItPolicyPrecedence
## SYNOPSIS
Set Falcon for IT policy precedence
## DESCRIPTION
Requires 'IT Automation - Policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Platform|String|Operating system platform|||`Windows`<BR>`Mac`<BR>`Linux`|||
|Id|String[]|Policy identifiers in desired precedence order||||X|X|
## SYNTAX
```powershell
Set-FalconItPolicyPrecedence [-Platform] <String> [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /it-automation/entities/policies-precedence/v1
```
### falconpy
[ITAutomationUpdatePoliciesPrecedence](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationUpdatePoliciesPrecedence)
## USAGE
### Set policy precedence
**NOTE**: All policy ids (with the exception of `platform_default`) must be supplied in desired precedence order.
```powershell
Set-FalconItPolicyPrecedence -Platform Mac -Id <id>,<id>,<id>
```

_2025-09-19: PSFalcon v2.2.9_