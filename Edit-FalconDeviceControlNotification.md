# Edit-FalconDeviceControlNotification
## SYNOPSIS
Modify default Device Control notification settings
## DESCRIPTION
Requires 'Device control policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Bluetooth|Object|Bluetooth custom notification settings ('blocked_notification')|||||X|
|Usb|Object|USB custom notification settings ('blocked_notification', 'restricted_notification')|||||X|
## SYNTAX
```powershell
Edit-FalconDeviceControlNotification [-Bluetooth] <Object> [-Usb] <Object> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /policy/entities/device-control-default-settings/v1
```
### falconpy
[updateDefaultDeviceControlSettings](https://github.com/CrowdStrike/falconpy/wiki/device-control-policies#updateDefaultDeviceControlSettings)
## USAGE

_2025-08-05: PSFalcon v2.2.9_
