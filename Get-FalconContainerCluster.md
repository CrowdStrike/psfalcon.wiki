# Get-FalconContainerCluster
## SYNOPSIS
Search for Falcon Cloud Security Kubernetes clusters
## DESCRIPTION
Requires 'Falcon Container Image: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`last_seen`||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request||||||
|Offset|Int32|Position to begin retrieving results||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconContainerCluster [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /container-security/combined/clusters/v1
```
### falconpy
[ReadClusterCombined](https://github.com/CrowdStrike/falconpy/wiki/falcon-container#ReadClusterCombined)
## USAGE
### List acknowledged clusters
```powershell
Get-FalconContainerCluster -ClusterService eks
```

_2024-09-03: PSFalcon v2.2.7_
