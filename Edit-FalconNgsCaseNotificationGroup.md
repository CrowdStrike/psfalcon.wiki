# Edit-FalconNgsCaseNotificationGroup
## SYNOPSIS
Modify a Falcon NGSIEM case notification group
## DESCRIPTION
Requires 'Case Templates: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Notification group name|||||X|
|Description|String|Notification group description|||||X|
|Channel|Object[]|Objects containing 'channels' properties ('channel_id', 'channel_name', 'recipients', 'type')|||||X|
|Id|String|Notification group identifier||||X|X|
## SYNTAX
```powershell
Edit-FalconNgsCaseNotificationGroup [[-Name] <String>] [[-Description] <String>] [[-Channel] <Object[]>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /casemgmt/entities/notification-groups/v1
```
### falconpy
[entities_notification_groups_patch_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#entities_notification_groups_patch_v1)
## USAGE
### Update a notification group
```powershell
Edit-FalconNgsCaseNotificationGroup -Name 'EU Analysts' -Description 'Security team analysts located in the EU.' -Channel @{ config_id = 'id'; type = 'slack' } -Id <id>
```
_2025-09-26: PSFalcon v2.2.9_
