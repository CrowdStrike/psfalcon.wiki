# New-FalconNgsCaseTemplate
## SYNOPSIS
Create a Falcon NGSIEM case template
## DESCRIPTION
Requires 'Case Templates: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Name|String|Case template name|||||X|
|Description|String|Case template description|||||X|
|SlaId|String|SLA identifier|||||X|
|Field|Object[]|Objects containing 'fields' properties ('data_type', 'input_type', 'multivalued', 'name', 'options', 'required')|||||X|
## SYNTAX
```powershell
New-FalconNgsCaseTemplate [-Name] <String> [[-Description] <String>] [[-SlaId] <String>] [[-Field] <Object[]>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
POST /casemgmt/entities/templates/v1
```
### falconpy
[entities_templates_post_v1](https://github.com/CrowdStrike/falconpy/wiki/casemgmt#entities_templates_post_v1)
## USAGE
### Create a case template
```powershell
New-FalconNgsCaseTemplate -Name 'Priority Template' -Description 'Template for priority cases' -SlaId <id> -Field @{ data_type = 'string'; input_type = 'dropdown'; multivalued = $true; name = 'Priority'; options = @(@{ value = 'High'}, @{ value = 'Low' }); required = $true }, @{ data_type = 'string'; input_type = 'textarea'; multivalued = $false; name = 'Description'; required = $true }
```
_2025-09-26: PSFalcon v2.2.9_
