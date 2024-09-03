# Get-FalconContainerCount
## SYNOPSIS
List resource counts from Falcon Cloud Security
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Resource|String|Falcon Cloud Security resource to count [default: containers]||||||
|Type|String|Retrieve specific counts by type [default: count]||||||
## SYNTAX
```powershell
Get-FalconContainerCount [[-Filter] <String>] [[-Resource] <String>] [[-Type] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/aggregates/{resource}/{type}/v1
```
## USAGE

_2024-09-03: PSFalcon v2.2.7_
