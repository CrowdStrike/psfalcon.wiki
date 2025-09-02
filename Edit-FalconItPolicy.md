# Edit-FalconItPolicy
## SYNOPSIS
Modify Falcon for IT policies
## DESCRIPTION
Requires 'IT Automation - Policies: Write'.
## PARAMETERS
|Name|Type|Description|Min|Max|Allowed|Pipeline|PipelineByName|
|----|----|-----------|---|---|-------|--------|--------------|
|Id|String|Policy identifier|||||X|
|Name|String|Policy name|||||X|
|Description|String|Description of the policy|||||X|
|Config|Object|Policy settings|||||X|
|Enabled|Boolean|Policy enablement status|||||X|
## SYNTAX
```powershell
Edit-FalconItPolicy [-Id] <String> [[-Name] <String>] [[-Description] <String>] [[-Config] <Object>] [[-Enabled] <Boolean>] [-WhatIf] [-Confirm] [<CommonParameters>]
```
## REFERENCE
### Endpoints
```
PATCH /it-automation/entities/policies/v1
```
### falconpy
[ITAutomationUpdatePolicies](https://github.com/CrowdStrike/falconpy/wiki/it-automation#ITAutomationUpdatePolicies)
## USAGE
### Modify a policy
```powershell
$Config = @{
  concurrency = @{
    concurrent_host_file_transfer_limit = 1000
    concurrent_host_limit = 100
    concurrent_task_limit = 5
  }
  execution = @{
    enable_os_query = $true
    enable_python_execution = $false
    enable_script_execution = $true
    execution_timeout = 15
    execution_timeout_unit = 'Minutes'
  }
  resources = @{
    cpu_throttle = 50
    memory_allocation = 1000
    memory_allocation_unit = 'MB'
  }
}
Edit-FalconItPolicy -Id <id> -Description 'update description' -Config $Config
```

_2025-09-02: PSFalcon v2.2.9_