# Get-FalconDataProtectionPolicy
## SYNOPSIS
Search for Falcon Data Protection policies
## DESCRIPTION
Requires 'Data Protection: Read'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String[]|Policy identifier||||X|X|
|PlatformName|String|Operating system platform|||`mac`<BR>`win`|||
|Filter|String|[Falcon Query Language](Filtering-Results) expression to limit results<BR><BR>`created_at`<BR>`created_by`<BR>`description`<BR>`is_default`<BR>`is_enabled`<BR>`modified_at`<BR>`modified_by`<BR>`name`<BR>`precedence`<BR>`properties.allow_notifications`<BR>`properties.be_exclude_domains`<BR>`properties.be_paste_clipboard_max_size`<BR>`properties.be_paste_clipboard_max_size_unit`<BR>`properties.be_paste_clipboard_min_size`<BR>`properties.be_paste_clipboard_min_size_unit`<BR>`properties.be_paste_clipboard_over_size_behaviour_block`<BR>`properties.be_paste_timeout_duration_milliseconds`<BR>`properties.be_paste_timeout_response`<BR>`properties.be_upload_timeout_duration_seconds`<BR>`properties.be_upload_timeout_response`<BR>`properties.besplash_custom_message`<BR>`properties.besplash_enabled`<BR>`properties.besplash_message_source`<BR>`properties.block_all_data_access`<BR>`properties.block_notifications`<BR>`properties.browsers_without_active_extension`<BR>`properties.classifications`<BR>`properties.custom_allow_notification`<BR>`properties.custom_block_notification`<BR>`properties.enable_clipboard_inspection`<BR>`properties.enable_content_inspection`<BR>`properties.enable_context_inspection`<BR>`properties.enable_end_user_notifications_unsupported_browser`<BR>`properties.enable_network_inspection`<BR>`properties.evidence_download_enabled`<BR>`properties.evidence_duplication_enabled_default`<BR>`properties.evidence_encrypted_enabled`<BR>`properties.evidence_storage_free_disk_perc`<BR>`properties.evidence_storage_max_size`<BR>`properties.inspection_depth`<BR>`properties.max_file_size_to_inspect`<BR>`properties.max_file_size_to_inspect_unit`<BR>`properties.min_confidence_level`<BR>`properties.network_inspection_files_exceeding_size_limit`<BR>`properties.similarity_detection`<BR>`properties.similarity_threshold`<BR>`properties.unsupported_browsers_action`||||||
|Sort|String|Property and direction to sort results|||`created_at\|asc`<BR>`created_at\|desc`<BR>`modified_at\|asc`<BR>`modified_at\|desc`<BR>`name\|asc`<BR>`name\|desc`<BR>`precedence\|asc`<BR>`precedence\|desc`|||
|Limit|Int32|Maximum number of results per request [default: 100]|`1`|`500`||||
|Offset|Int32|Position to begin retrieving results||||||
|Detailed|Switch|Retrieve detailed information||||||
|All|Switch|Repeat requests until all available results are retrieved||||||
|Total|Switch|Display total result count instead of results||||||
## SYNTAX
```powershell
Get-FalconDataProtectionPolicy [-PlatformName] <String> [[-Filter] <String>] [[-Sort] <String>] [[-Limit] <Int32>] [-Offset <Int32>] [-Detailed] [-All] [-Total] [-WhatIf] [-Confirm] [<CommonParameters>]
```
```powershell
Get-FalconDataProtectionPolicy -Id <String[]> [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
GET /data-protection/entities/policies/v2
GET /data-protection/queries/policies/v2
```
## USAGE

_2025-10-24: PSFalcon v2.3.0_