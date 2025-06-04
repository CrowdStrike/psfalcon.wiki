# Get-FalconAsset
## SYNOPSIS
Search for assets in Falcon Discover
## DESCRIPTION
Requires 'Falcon Discover: Read' and 'Falcon Discover IoT: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Asset identifier||||X|X|
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`account_enabled`<BR>`ad_user_account_control`<BR>`agent_version`<BR>`aid`<BR>`assigned_to`<BR>`bios_manufacturer`<BR>`bios_version`<BR>`cid`<BR>`city`<BR>`classification`<BR>`confidence`<BR>`country`<BR>`cpu_manufacturer`<BR>`creation_timestamp`<BR>`current_local_ip`<BR>`data_providers`<BR>`data_providers_count`<BR>`department`<BR>`descriptions`<BR>`discoverer_aids`<BR>`discoverer_count`<BR>`discoverer_platform_names`<BR>`discoverer_product_type_descs`<BR>`discoverer_tags`<BR>`email`<BR>`entity_type`<BR>`external_ip`<BR>`field_metadata`<BR>`first_discoverer_aid`<BR>`first_discoverer_ip`<BR>`first_seen_timestamp`<BR>`fqdn`<BR>`groups`<BR>`hostname`<BR>`id`<BR>`internet_exposure`<BR>`kernel_version`<BR>`last_discoverer_aid`<BR>`last_seen_timestamp`<BR>`local_ip_addresses`<BR>`local_ips_count`<BR>`location`<BR>`mac_addresses`<BR>`machine_domain`<BR>`managed_by`<BR>`network_interfaces`<BR>`network_interfaces.interface_alias`<BR>`network_interfaces.interface_description`<BR>`network_interfaces.local_ip`<BR>`network_interfaces.mac_address`<BR>`network_interfaces.network_prefix`<BR>`number_of_disk_drives`<BR>`object_guid`<BR>`object_sid`<BR>`os_is_eol`<BR>`os_service_pack`<BR>`os_version`<BR>`ou`<BR>`owned_by`<BR>`physical_core_count`<BR>`platform_name`<BR>`processor_package_count`<BR>`product_type`<BR>`product_type_desc`<BR>`reduced_functionality_mode`<BR>`servicenow_id`<BR>`site_name`<BR>`state`<BR>`system_manufacturer`<BR>`system_product_name`<BR>`system_serial_number`<BR>`tags`<BR>`used_for`<BR><BR>Account:<BR>`account_name`<BR>`account_type`<BR>`admin_privileges`<BR>`cid`<BR>`first_seen_timestamp`<BR>`id`<BR>`last_failed_login_hostname`<BR>`last_failed_login_timestamp`<BR>`last_failed_login_type`<BR>`last_successful_login_host_city`<BR>`last_successful_login_host_country`<BR>`last_successful_login_hostname`<BR>`last_successful_login_remote_ip`<BR>`last_successful_login_timestamp`<BR>`last_successful_login_type`<BR>`login_domain`<BR>`password_last_set_timestamp`<BR>`user_sid`<BR>`username`<BR><BR>External:<BR>`asset_id`<BR>`asset_type`<BR>`confidence`<BR>`connectivity_status`<BR>`criticality`<BR>`criticality_description`<BR>`criticality_timestamp`<BR>`criticality_username`<BR>`data_providers`<BR>`discovered_by`<BR>`dns_domain.fqdn`<BR>`dns_domain.isps`<BR>`dns_domain.parent_domain`<BR>`dns_domain.resolved_ips`<BR>`dns_domain.services.applications.category`<BR>`dns_domain.services.applications.cpe`<BR>`dns_domain.services.applications.name`<BR>`dns_domain.services.applications.vendor`<BR>`dns_domain.services.applications.version`<BR>`dns_domain.services.cloud_provider`<BR>`dns_domain.services.cpes`<BR>`dns_domain.services.first_seen`<BR>`dns_domain.services.hosting_provider`<BR>`dns_domain.services.id`<BR>`dns_domain.services.last_seen`<BR>`dns_domain.services.platform_name`<BR>`dns_domain.services.port`<BR>`dns_domain.services.protocol`<BR>`dns_domain.services.protocol_port`<BR>`dns_domain.services.status`<BR>`dns_domain.services.status_code`<BR>`dns_domain.services.transport`<BR>`dns_domain.type`<BR>`first_seen`<BR>`id`<BR>`internet_exposure`<BR>`ip.aid`<BR>`ip.asn`<BR>`ip.cloud_vm.description`<BR>`ip.cloud_vm.instance_id`<BR>`ip.cloud_vm.lifecycle`<BR>`ip.cloud_vm.mac_address`<BR>`ip.cloud_vm.owner_id`<BR>`ip.cloud_vm.platform`<BR>`ip.cloud_vm.private_ip`<BR>`ip.cloud_vm.public_ip`<BR>`ip.cloud_vm.region`<BR>`ip.cloud_vm.security_groups`<BR>`ip.cloud_vm.source`<BR>`ip.cloud_vm.status`<BR>`ip.fqdns`<BR>`ip.ip_address`<BR>`ip.isp`<BR>`ip.location.area_code`<BR>`ip.location.city`<BR>`ip.location.country_code`<BR>`ip.location.country_name`<BR>`ip.location.postal_code`<BR>`ip.location.region_code`<BR>`ip.location.region_name`<BR>`ip.location.timezone`<BR>`ip.ptr`<BR>`ip.services.applications.category`<BR>`ip.services.applications.cpe`<BR>`ip.services.applications.name`<BR>`ip.services.applications.vendor`<BR>`ip.services.applications.version`<BR>`ip.services.cloud_provider`<BR>`ip.services.cpes`<BR>`ip.services.first_seen`<BR>`ip.services.last_seen`<BR>`ip.services.platform_name`<BR>`ip.services.port`<BR>`ip.services.protocol`<BR>`ip.services.protocol_port`<BR>`ip.services.status`<BR>`ip.services.status_code`<BR>`ip.services.transport`<BR>`last_seen`<BR>`manual`<BR>`perimeter`<BR>`subsidiaries.id`<BR>`subsidiaries.name`<BR>`triage.action`<BR>`triage.assigned_to`<BR>`triage.description`<BR>`triage.status`<BR>`triage.updated_by`<BR>`triage.updated_timestamp`<BR><BR>IoT:<BR>`device_family`<BR>`device_class`<BR>`device_type`<BR>`device_mode`<BR>`business_criticality`<BR>`line_of_business`<BR>`virtual_zone`<BR>`subnet`<BR>`purdue_level`<BR>`vlan`<BR>`local_ip_addresses`<BR>`mac_addresses`<BR>`physical_connections_count`<BR>`data_providers`<BR><BR>Login:<BR>`account_id`<BR>`account_name`<BR>`account_type`<BR>`admin_privileges`<BR>`aggregation_time_interval`<BR>`aid`<BR>`cid`<BR>`failure_description`<BR>`host_city`<BR>`host_country`<BR>`host_id`<BR>`hostname`<BR>`id`<BR>`is_suspicious`<BR>`local_ip`<BR>`login_domain`<BR>`login_event_count`<BR>`login_status`<BR>`login_timestamp`<BR>`login_type`<BR>`remote_ip`<BR>`user_sid`<BR>`username`<BR>||||||
|Sort|String|Property and direction to sort results||||||
|Limit|Int32|Maximum number of results per request||||||
|Include|String[]|Include additional properties|||`login_event`<BR>`browser_extension`<BR>`host_info`<BR>`install_usage`<BR>`system_insights`<BR>`third_party`<BR>`risk_factors`|||
|Offset|Int32|Position to begin retrieving results||||||
|After|String|Pagination token to retrieve the next set of results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
|Account|Switch|Search for user account assets||||||
|Application|Switch|Search for applications||||||
|External|Switch|Search for external assets||||||
|IoT|Switch|Search for IoT assets||||||
|Login|Switch|Search for login events||||||
## SYNTAX
```powershell
Get-FalconAsset [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [[-Include] <String[]>] [-Offset <Int32>] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset -Id <String[]> -External [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset -Id <String[]> -Login [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset -Id <String[]> -IoT [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset -Id <String[]> -Application [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset -Id <String[]> -Account [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] -External [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] -Login [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-After <String>] [-Detailed] [-All] [-Total] -IoT [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-All] [-Total] -Application [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [[-Include] <String[]>] [-Offset <Int32>] [-Detailed] [-All] [-Total] -Account [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [[-Include] <String[]>] [-After <String>] -Detailed [-All] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconAsset [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [[-Include] <String[]>] [-After <String>] -Detailed [-All] -Application [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /discover/combined/applications/v1
GET /discover/combined/hosts/v1
GET /discover/entities/accounts/v1
GET /discover/entities/applications/v1
GET /discover/entities/hosts/v1
GET /discover/entities/iot-hosts/v1
GET /discover/entities/logins/v1
GET /discover/queries/accounts/v1
GET /discover/queries/applications/v1
GET /discover/queries/hosts/v1
GET /discover/queries/iot-hosts/v2
GET /discover/queries/logins/v1
GET /fem/entities/external-assets/v1
GET /fem/queries/external-assets/v1
```
### falconpy
[query_hosts](https://github.com/CrowdStrike/falconpy/wiki/discover#query_hosts)<BR>[get_external_assets](https://github.com/CrowdStrike/falconpy/wiki/exposure-management#get_external_assets)<BR>[get_logins](https://github.com/CrowdStrike/falconpy/wiki/discover#get_logins)<BR>[get_iot_hosts](https://github.com/CrowdStrike/falconpy/wiki/discover#get_iot_hosts)<BR>[get_hosts](https://github.com/CrowdStrike/falconpy/wiki/discover#get_hosts)<BR>[get_applications](https://github.com/CrowdStrike/falconpy/wiki/discover#get_applications)<BR>[get_accounts](https://github.com/CrowdStrike/falconpy/wiki/discover#get_accounts)<BR>[query_external_assets](https://github.com/CrowdStrike/falconpy/wiki/exposure-management#query_external_assets)<BR>[query_logins](https://github.com/CrowdStrike/falconpy/wiki/discover#query_logins)<BR>[query_iot_hostsV2](https://github.com/CrowdStrike/falconpy/wiki/discover#query_iot_hostsV2)<BR>[query_applications](https://github.com/CrowdStrike/falconpy/wiki/discover#query_applications)<BR>[query_accounts](https://github.com/CrowdStrike/falconpy/wiki/discover#query_accounts)<BR>[combined_hosts](https://github.com/CrowdStrike/falconpy/wiki/discover#combined_hosts)<BR>[combined_applications](https://github.com/CrowdStrike/falconpy/wiki/discover#combined_applications)
## USAGE
### Find Unmanaged Assets within a given Subnet
```powershell
Get-FalconAsset -Filter "entity_type:'unmanaged'+network_interfaces.local_ip:'192.168.25.0/24'" [-Detailed] [-All]
```
### Find assets using a filtered search
```powershell
Get-FalconAsset -Filter "entity_type:'managed'+product_type_desc:'Workstation'+platform_name:'Windows'+last_seen_timestamp:>'now-7d'" [-Detailed] [-All]
```
### Get information about specific assets
```powershell
Get-FalconAsset -Id <id>, <id>
```
### List assets found by Falcon Network Scanning
```powershell
Get-FalconAsset -Filter "entity_type:'unsupported'+data_providers:'Falcon network scan'" -Detailed -All
```
_2025-06-04: PSFalcon v2.2.8_
