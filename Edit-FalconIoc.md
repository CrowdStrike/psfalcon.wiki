# Edit-FalconIoc
## SYNOPSIS
Modify custom indicators
## DESCRIPTION
Requires 'IOC Manager APIs: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|InputObject|Object[]|One or more indicators to modify in a single request||||X||
|Action|String|Action to perform when a host observes the indicator||||||
|Platform|String[]|Operating system platform||||||
|Severity|String|Severity level||||||
|Source|String|Origination source|`1`|`256`||||
|Description|String|Indicator description||||||
|Filename|String|Indicator filename, used with hash values||||||
|Tag|String[]|Indicator tag||||||
|MobileAction|String|Action to perform when a mobile device observes the indicator|||`allow`<BR>`detect`<BR>`no_action`<BR>`prevent`|||
|HostGroup|String[]|Host group identifier||||||
|AppliedGlobally|Boolean|Assign to all host groups||||||
|Expiration|String|Expiration date and time (UTC ISO 8601). When an indicator expires it is set to 'no_action'.||||||
|FromParent|Boolean|Inheritance from parent CID||||||
|Comment|String|Audit log comment||||||
|Retrodetect|Boolean|Generate retroactive detections for hosts that have observed the indicator||||||
|IgnoreWarning|Boolean|Ignore warnings and modify all indicators||||||
|Id|String|Indicator identifier||||||
## SYNTAX
```powershell
Edit-FalconIoc [[-Action] <String>] [[-Platform] <String[]>] [[-Severity] <String>] [[-Source] <String>] [[-Description] <String>] [[-Filename] <String>] [[-Tag] <String[]>] [[-MobileAction] <String>] [[-HostGroup] <String[]>] [[-AppliedGlobally] <Boolean>] [[-Expiration] <String>] [[-FromParent] <Boolean>] [[-Comment] <String>] [[-Retrodetect] <Boolean>] [[-IgnoreWarning] <Boolean>] [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Edit-FalconIoc -InputObject <Object[]> [[-Comment] <String>] [[-Retrodetect] <Boolean>] [[-IgnoreWarning] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /iocs/entities/indicators/v1
```
### falconpy
[indicator_update_v1](https://github.com/CrowdStrike/falconpy/wiki/ioc#indicator_update_v1)
## USAGE
### Updating an indicator by identifier
```powershell
Edit-FalconIoc -Id <id> -Source testSource -Action detect -Severity low -Description 'test description update' -Platforms windows -Tags test_tag2 -HostGroup all -Expiration '2021-05-01T12:00:00Z'
```

_2025-09-19: PSFalcon v2.2.9_