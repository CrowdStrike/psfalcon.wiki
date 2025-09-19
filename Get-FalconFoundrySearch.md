# Get-FalconFoundrySearch
## SYNOPSIS
Get the results of a saved search
## DESCRIPTION
Requires 'App Logs: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Search identifier||||||
|AppId|String|Foundry application identifier||||||
|InferJsonTypes|Boolean|Whether to try to infer data types in json event response instead of returning map[string]string||||||
|Limit|String|Maximum number of results per request||||||
|MatchResponseSchema|Boolean|Whether to validate search results against their schema||||||
|Metadata|Boolean|Whether to include metadata in the response||||||
|JobStatusOnly|Boolean|Whether to include job status and remove results in the response||||||
|Offset|String|Position to begin retrieving results||||||
## SYNTAX
```powershell
Get-FalconFoundrySearch [-Id] <String> [[-AppId] <String>] [[-InferJsonTypes] <Boolean>] [[-Limit] <String>] [[-MatchResponseSchema] <Boolean>] [[-Metadata] <Boolean>] [[-JobStatusOnly] <Boolean>] [-Offset <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /loggingapi/entities/saved-searches/execute/v1
```
### falconpy
[GetSavedSearchesExecuteV1](https://github.com/CrowdStrike/falconpy/wiki/foundry-logscale#GetSavedSearchesExecuteV1)
## USAGE

_2025-09-19: PSFalcon v2.2.9_