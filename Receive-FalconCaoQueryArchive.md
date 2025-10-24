# Receive-FalconCaoQueryArchive
## SYNOPSIS
Download an archive containing Falcon Counter Adversary Operations queries
## DESCRIPTION
Requires 'CAO Hunting: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Path|String|Destination path||||||
|Language|String|Query language|||`__all__`<BR>`cql`<BR>`snort`<BR>`suricata`<BR>`yara`|||
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Type|String|Archive type [default: zip]|||`gzip`<BR>`zip`|||
|Force|Switch|Overwrite an existing file when present||||||
## SYNTAX
```powershell
Receive-FalconCaoQueryArchive [-Path] <String> [-Language] <String> [[-Filter] <String>] [[-Type] <String>] [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /hunting/entities/archive-exports/v1
```
### falconpy
[GetArchiveExport](https://github.com/CrowdStrike/falconpy/wiki/hunting#GetArchiveExport)
## USAGE

_2025-10-24: PSFalcon v2.3.0_