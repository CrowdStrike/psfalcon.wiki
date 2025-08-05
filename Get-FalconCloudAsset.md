# Get-FalconCloudAsset
## SYNOPSIS
Search for Falcon Cloud Security assets
## DESCRIPTION
Requires 'Cloud Security API Assets: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Asset identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results||||||
|Sort|String|Property and direction to sort results|||`account_id\|asc`<BR>`account_id\|desc`<BR>`account_name\|asc`<BR>`account_name\|desc`<BR>`active\|asc`<BR>`active\|desc`<BR>`cloud_provider\|asc`<BR>`cloud_provider\|desc`<BR>`cluster_id\|asc`<BR>`cluster_id\|desc`<BR>`cluster_name\|asc`<BR>`cluster_name\|desc`<BR>`creation_time\|asc`<BR>`creation_time\|desc`<BR>`data_classifications.found\|asc`<BR>`data_classifications.found\|desc`<BR>`data_classifications.scanned\|asc`<BR>`data_classifications.scanned\|desc`<BR>`first_seen\|asc`<BR>`first_seen\|desc`<BR>`id\|asc`<BR>`id\|desc`<BR>`instance_id\|asc`<BR>`instance_id\|desc`<BR>`instance_state\|asc`<BR>`instance_state\|desc`<BR>`ioa_count\|asc`<BR>`ioa_count\|desc`<BR>`iom_count\|asc`<BR>`iom_count\|desc`<BR>`managed_by\|asc`<BR>`managed_by\|desc`<BR>`organization_Id\|asc`<BR>`organization_Id\|desc`<BR>`os_version\|asc`<BR>`os_version\|desc`<BR>`platform_name\|asc`<BR>`platform_name\|desc`<BR>`publicly_exposed\|asc`<BR>`publicly_exposed\|desc`<BR>`region\|asc`<BR>`region\|desc`<BR>`resource_id\|asc`<BR>`resource_id\|desc`<BR>`resource_name\|asc`<BR>`resource_name\|desc`<BR>`resource_type\|asc`<BR>`resource_type\|desc`<BR>`resource_type_name\|asc`<BR>`resource_type_name\|desc`<BR>`service\|asc`<BR>`service\|desc`<BR>`ssm_managed\|asc`<BR>`ssm_managed\|desc`<BR>`status\|asc`<BR>`status\|desc`<BR>`tenant_id\|asc`<BR>`tenant_id\|desc`<BR>`updated_at\|asc`<BR>`updated_at\|desc`<BR>`vmware.guest_os_id\|asc`<BR>`vmware.guest_os_id\|desc`<BR>`vmware.guest_os_version\|asc`<BR>`vmware.guest_os_version\|desc`<BR>`vmware.host_system_name\|asc`<BR>`vmware.host_system_name\|desc`<BR>`vmware.host_type\|asc`<BR>`vmware.host_type\|desc`<BR>`vmware.instance_uuid\|asc`<BR>`vmware.instance_uuid\|desc`<BR>`vmware.vm_host_name\|asc`<BR>`vmware.vm_host_name\|desc`<BR>`vmware.vm_tools_status\|asc`<BR>`vmware.vm_tools_status\|desc`<BR>`zone\|asc`<BR>`zone\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 500]|`1`|`1000`||||
|Offset|String|Position to begin retrieving results||||||
|After|String|Pagination token to retrieve the next set of results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconCloudAsset [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <String>] [-After <String>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconCloudAsset [-Id] <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /cloud-security-assets/entities/resources/v1
GET /cloud-security-assets/queries/resources/v1
```
### falconpy
[cloud_security_assets_queries](https://github.com/CrowdStrike/falconpy/wiki/cloud-security-assets#cloud_security_assets_queries)<BR>[cloud_security_assets_entities_get](https://github.com/CrowdStrike/falconpy/wiki/cloud-security-assets#cloud_security_assets_entities_get)
## USAGE

_2025-08-05: PSFalcon v2.2.9_
