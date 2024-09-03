# Get-FalconThreatGraphEdge
## SYNOPSIS
Use the Falcon ThreatGraph to retrieve a list of available edge types or edges related to a vertex
## DESCRIPTION
Requires 'Threatgraph: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Vertex identifier||||X|X|
|EdgeType|String|Edge type|||||X|
|Scope|String|Scope of the request|||`cspm`<BR>`customer`<BR>`cwpp`<BR>`device`<BR>`global`||X|
|Direction|String|Edge direction||||||
|Nano|Boolean|Return nano-precision entity timestamps||||||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`100`||||
|Offset|String|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconThreatGraphEdge [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconThreatGraphEdge [-Id] <String> [-EdgeType] <String> [[-Scope] <String>] [[-Direction] <String>] [[-Nano] <Boolean>] [[-Limit] <Int32>] [-Offset <String>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /threatgraph/combined/edges/v1
GET /threatgraph/queries/edge-types/v1
```
### falconpy
[queries_edgetypes_get](https://github.com/CrowdStrike/falconpy/wiki/threatgraph#queries_edgetypes_get)<BR>[combined_edges_get](https://github.com/CrowdStrike/falconpy/wiki/threatgraph#combined_edges_get)
## USAGE

_2024-09-03: PSFalcon v2.2.7_
