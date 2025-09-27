# New-FalconNgsCaseNotificationGroup
## SYNOPSIS
Create a Falcon NGSIEM case notification group
## DESCRIPTION
Requires 'Case Templates: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Notification group name|||||X|
|Description|String|Notification group description|||||X|
|Channel|Object[]|Objects containing 'channels' properties ('config_id', 'config_name', 'recipients', 'type')|||||X|
## SYNTAX
```powershell
New-FalconNgsCaseNotificationGroup [-Name] <String> [[-Description] <String>] [[-Channel] <Object[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /casemgmt/entities/notification-groups/v1
```
### falconpy
[entities_notification_groups_post_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#entities_notification_groups_post_v1)
## USAGE
### Create a notification group
```powershell
New-FalconNgsCaseNotificationGroup -Name Finance -Description 'Finance analysts and managers' -Channel @{ config_id = 'id'; type = 'slack' }
```
_See [Get-FalconWorkflowIntegration](Get-FalconWorkflowIntegration)_.

_2025-09-26: PSFalcon v2.2.9_
