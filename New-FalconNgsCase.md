# New-FalconNgsCase
## SYNOPSIS
Create a Falcon NGSIEM case
## DESCRIPTION
Requires 'Cases: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Case name|||||X|
|Severity|String|Case severity|||||X|
|Description|String|Case description|||||X|
|Status|String|Case status|||`new`<BR>`in_progress`<BR>`reopened`<BR>`closed`||X|
|Evidence|Object|Object containing evidence properties ('alerts', 'events', 'leads')|||||X|
|Tag|String[]|Case tags|||||X|
|AssignedUuid|String|User identifier for case assignment|||||X|
|Template|Object|Object containing case template properties ('id')|||||X|
## SYNTAX
```powershell
New-FalconNgsCase [-Name] <String> [-Severity] <String> [[-Description] <String>] [[-Status] <String>] [[-Evidence] <Object>] [[-Tag] <String[]>] [[-AssignedUuid] <String>] [[-Template] <Object>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PUT /cases/entities/cases/v2
```
### falconpy
[entities_cases_put_v2](https://github.com/CrowdStrike/falconpy/wiki/cases#entities_cases_put_v2)
## USAGE
### Create a case
```powershell
New-FalconNgsCase -Name 'P1: Unauthorized Access' -Evidence @{ alerts = @(@{ id = 'id'}); events = @(@{ id = 'id'})} -Severity 90 -Tag 'unauthorized-access','P1' -Template @{ id = 'id' }
```
_2025-09-22: PSFalcon v2.2.9_
