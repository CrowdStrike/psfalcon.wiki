# Remove-FalconItUserGroup
## SYNOPSIS
Remove Falcon for IT user groups
## DESCRIPTION
Requires 'IT Automation - User Groups: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|User group identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconItUserGroup [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /it-automation/entities/it-user-groups/v1
```
### falconpy
[ITAutomationDeleteUserGroup](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationDeleteUserGroup)
## USAGE

_2025-08-25: PSFalcon v2.2.9_
