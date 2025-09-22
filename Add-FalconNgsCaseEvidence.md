# Add-FalconNgsCaseEvidence
## SYNOPSIS
Add alerts or events to a Falcon NGSIEM case
## DESCRIPTION
Requires 'Cases: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|AlertId|String[]|Alert identifier||||||
|EventId|String[]|Event identifier||||||
|Id|String|Case identifier||||X|X|
## SYNTAX
```powershell
Add-FalconNgsCaseEvidence [-AlertId] <String[]> [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Add-FalconNgsCaseEvidence [-EventId] <String[]> [-Id] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /cases/entities/alert-evidence/v1
POST /cases/entities/event-evidence/v1
```
### falconpy
[entities_alert_evidence_post_v1](https://github.com/CrowdStrike/falconpy/wiki/cases#entities_alert_evidence_post_v1)<BR>[entities_event_evidence_post_v1](https://github.com/CrowdStrike/falconpy/wiki/cases#entities_event_evidence_post_v1)
## USAGE
### Add alerts to a case
```powershell
Add-FalconNgsCaseEvidence -AlertId <id>,<id> -Id <id>
```
### Add events to a case
```powershell
Add-FalconNgsCaseEvidence -EventId <id>,<id> -Id <id>
```
_2025-09-22: PSFalcon v2.2.9_
