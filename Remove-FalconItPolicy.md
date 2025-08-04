# Remove-FalconItPolicy
## SYNOPSIS
Remove Falcon for IT policies
## DESCRIPTION
Requires 'IT Automation - Policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Policy identifier||||X|X|
## SYNTAX
```powershell
Remove-FalconItPolicy [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
DELETE /it-automation/entities/policies/v1
```
## USAGE

_2025-08-04: PSFalcon v2.2.9_
