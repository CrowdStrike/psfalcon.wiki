# Edit-FalconDataProtectionPolicy
## SYNOPSIS
Modify a Falcon Data Protection policy
## DESCRIPTION
Requires 'Data Protection: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|InputObject|Object[]|One or more policies to modify in a request||||X||
|PlatformName|String|Operating system|||`win`<BR>`mac`|||
|Id|String|Policy identifier||||||
|Name|String|Policy name||||||
|Description|String|Policy description||||||
|HostGroup|Object|Assigned host groups||||||
|IsEnabled|Boolean|Policy status||||||
|Precedence|Int32|Policy precedence||||||
|PolicyProperties|Object|An object containing policy properties||||||
## SYNTAX
```powershell
Edit-FalconDataProtectionPolicy [-PlatformName] <String> [-Id] <String> [[-Name] <String>] [[-Description] <String>] [[-HostGroup] <Object>] [[-IsEnabled] <Boolean>] [[-Precedence] <Int32>] [[-PolicyProperties] <Object>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Edit-FalconDataProtectionPolicy -InputObject <Object[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /data-protection/entities/policies/v2
```
## USAGE
### Enable a policy
```powershell
Edit-FalconDataProtectionPolicy -IsEnabled $true -Id <id>
```
_2025-10-24: PSFalcon v2.3.0_