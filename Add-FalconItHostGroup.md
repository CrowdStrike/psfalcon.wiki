# Add-FalconItHostGroup
## SYNOPSIS
Assign host groups to Falcon for IT policies
## DESCRIPTION
Requires 'IT Automation - Policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|PolicyId|String|Policy identifier||||||
|Id|String[]|Host group identifier||||X|X|
## SYNTAX
```powershell
Add-FalconItHostGroup [-PolicyId] <String> [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /it-automation/entities/policies-host-groups/v1
```
## USAGE
### Assign host groups to policies
```powershell
Add-FalconItHostGroup -PolicyId <id> -Id <id>
```
_2025-08-04: PSFalcon v2.2.9_
