# Get-FalconThreatGraphIndicator
## SYNOPSIS
Search the Falcon ThreatGraph for indicators seen by hosts
## DESCRIPTION
Requires 'Threatgraph: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Type|String|Indicator type|||`domain`<BR>`ipv4`<BR>`ipv6`<BR>`md5`<BR>`sha1`<BR>`sha256`|||
|Value|String|Indicator value||||||
|Nano|Boolean|Return nano-precision entity timestamps||||||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`100`||||
|Offset|String|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconThreatGraphIndicator [-Type] <String> [-Value] <String> [[-Nano] <Boolean>] [[-Limit] <Int32>] [-Offset <String>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /threatgraph/combined/ran-on/v1
```
### falconpy
[combined_ran_on_get](https://github.com/CrowdStrike/falconpy/wiki/threatgraph#combined_ran_on_get)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
