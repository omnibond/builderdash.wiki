This document provides a visual representation and explanation of the builderdash codebase call graph, showing how functions and methods interact with each other.

## Overview

The builderdash codebase consists of three main modules:
- **main.py**: Core build orchestration logic
- **kubevirt_operations.py**: Kubernetes/KubeVirt VM management operations
- **ssher.py**: SSH connection and remote command execution

## High-Level Architecture

```mermaid
graph TD
    A[main.main] --> B[main.runBuild]
    B --> C[main.processInitSection]
    B --> D[main.processSection]
    D --> E[main.dispatchOption]
    E --> F[Various Operations]
    F --> G[main.runCommand]
    G --> H[ssher.SSHConnection.run_command]
    
    C --> I[main.launchInstance]
    I --> J[main.awsInstance]
    I --> K[main.googleInstance]
    I --> L[main.kubevirt_instance]
    
    L --> M[kubevirt_operations.create_vm_and_wait_for_ip]
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style D fill:#fff4e1
    style E fill:#ffe1f5
    style G fill:#e1ffe1
```

## Main Execution Flow

```mermaid
graph LR
    Start[main.main] --> Parse[main.runBuild]
    Parse --> Init[main.processInitSection]
    Init --> Setup[main.Build.setup]
    Setup --> Launch[main.launchInstance]
    Launch --> Connect[main.ssh_connect]
    Connect --> Sections[main.processSection]
    Sections --> Dispatch[main.dispatchOption]
    Dispatch --> Execute[Operation Functions]
    Execute --> RunCmd[main.runCommand]
    RunCmd --> SSH[ssher.SSHConnection.run_command]
    
    style Start fill:#4CAF50,color:#fff
    style Parse fill:#2196F3,color:#fff
    style Dispatch fill:#FF9800,color:#fff
    style RunCmd fill:#9C27B0,color:#fff
```

## Core Module: main.py

### Entry Point and Build Orchestration

```mermaid
graph TD
    main[main.main] --> runBuild[main.runBuild]
    runBuild --> parseConfig[main.parseConfig]
    runBuild --> processInit[main.processInitSection]
    runBuild --> processSection[main.processSection]
    
    processInit --> buildSetup[main.Build.setup]
    processInit --> launch[main.launchInstance]
    processInit --> sshConnect[main.ssh_connect]
    
    processSection --> dispatch[main.dispatchOption]
    dispatch --> ops[Operation Functions]
    
    style main fill:#4CAF50,color:#fff
    style runBuild fill:#2196F3,color:#fff
    style dispatch fill:#FF9800,color:#fff
```

### Operation Dispatch System

The `dispatchOption` function routes configuration options to their respective handlers:

```mermaid
graph TD
    dispatch[main.dispatchOption] --> testtouch[main.testtouch]
    dispatch --> mkdir[main.makeDirectory]
    dispatch --> upload[main.upload_files]
    dispatch --> downloads[main.downloads]
    dispatch --> extract[main.extract]
    dispatch --> reporpms[main.repoRpms]
    dispatch --> pathrpms[main.pathRpms]
    dispatch --> builderdash[main.builderdash]
    dispatch --> copyfiles[main.copyFiles]
    dispatch --> movefiles[main.moveFiles]
    dispatch --> copysubtree[main.copySubtree]
    dispatch --> chmod[main.chmod]
    dispatch --> chown[main.chown]
    dispatch --> sourcescripts[main.sourceScripts]
    dispatch --> deletefiles[main.deleteFiles]
    dispatch --> commands[main.commandsexec]
    dispatch --> saveimage[main.saveImage]
    dispatch --> deleteinstance[main.deleteInstance]
    dispatch --> append[main.append]
    dispatch --> replace[main.replaceText]
    dispatch --> npm[main.npm]
    dispatch --> reboot[main.rebootFunc]
    dispatch --> envvar[main.envVariables]
    dispatch --> tar[main.createOrExtract]
    dispatch --> cloudyvars[main.setCloudyClusterEnvVars]
    
    style dispatch fill:#FF9800,color:#fff
    style reboot fill:#f44336,color:#fff
    style builderdash fill:#9C27B0,color:#fff
```

### Command Execution Flow

Most operations ultimately execute commands via SSH:

```mermaid
graph LR
    Op[Operation Function] --> RunCmd[main.runCommand]
    RunCmd --> Check{SSH Alive?}
    Check -->|No| Reconnect[main.ssh_connect]
    Check -->|Yes| SSH[ssher.SSHConnection.run_command]
    Reconnect --> SSH
    SSH --> Exec[ssher.ssh_run_cmd]
    Exec --> Result[Command Result]
    
    style RunCmd fill:#9C27B0,color:#fff
    style SSH fill:#2196F3,color:#fff
```

## Cloud Provider Integration

### Instance Launch Flow

```mermaid
graph TD
    launch[main.launchInstance] --> provider{Provider Type}
    provider -->|AWS| aws[main.awsInstance]
    provider -->|GCP| gcp[main.googleInstance]
    provider -->|KubeVirt| kubevirt[main.kubevirt_instance]
    
    aws --> handleUserData[main.handleUserData]
    aws --> genName[main.generate_and_set_instance_name]
    
    gcp --> genName
    gcp --> stop[main.stopInstance]
    
    kubevirt --> k8sSave[main.Build.k8s_save_config]
    kubevirt --> genName
    kubevirt --> genVM[kubevirt_operations.generate_rendered_vm_yaml_manifest]
    kubevirt --> createVM[kubevirt_operations.create_vm_and_wait_for_ip]
    
    style launch fill:#FF9800,color:#fff
    style aws fill:#FF6F00,color:#fff
    style gcp fill:#4285F4,color:#fff
    style kubevirt fill:#326CE5,color:#fff
```

### KubeVirt Operations

```mermaid
graph TD
    createVM[kubevirt_operations.create_vm_and_wait_for_ip] --> create[kubevirt_operations.create_vm]
    createVM --> waitVMI[kubevirt_operations.wait_for_vmi_running]
    createVM --> retain[kubevirt_operations.set_retainment_of_root_volume]
    createVM --> extractIP[kubevirt_operations.extract_ip_address]
    createVM --> delete[kubevirt_operations.delete_vm]
    
    waitVMI --> getVMI[kubevirt_operations.get_vmi]
    
    retain --> getPV[kubevirt_operations.get_pv_name_from_pvc]
    retain --> patchRetain[kubevirt_operations.patch_pv_to_retain]
    
    waitPVC[kubevirt_operations.wait_for_pvc_deletion_then_recreate] --> getPV
    waitPVC --> waitDelete[kubevirt_operations.wait_for_pvc_to_be_deleted]
    waitPVC --> patchNull[kubevirt_operations.patch_pv_to_nullify_claim_ref]
    waitPVC --> createPVC[kubevirt_operations.create_pvc_for_retained_pv]
    
    genVM[kubevirt_operations.generate_rendered_vm_yaml_manifest] --> genDict[kubevirt_operations.generate_vm_template_substitution_dictionary]
    createPVC --> genDict
    
    style createVM fill:#326CE5,color:#fff
    style waitVMI fill:#42A5F5,color:#fff
    style retain fill:#66BB6A,color:#fff
```

## SSH Connection Management

### SSH Connection Lifecycle

```mermaid
graph TD
    sshConnect[main.ssh_connect] --> createConn[SSHConnection.__init__]
    sshConnect --> connect[ssher.SSHConnection.connect]
    
    connect --> checkProxy{Has Proxy?}
    checkProxy -->|Yes| connectProxy[ssher.SSHConnection.__connect_proxy]
    checkProxy -->|Yes| openChannel[ssher.SSHConnection.__proxy_open_channel_to_target]
    checkProxy -->|No| connectTarget[ssher.SSHConnection.__connect_target]
    connectProxy --> openChannel
    openChannel --> connectTarget
    
    connectTarget --> sftp[ssher.SSHConnection.open_sftp]
    sftp --> alive[ssher.SSHConnection.is_alive]
    
    reconnect[ssher.SSHConnection.reconnect] --> disconnect[ssher.SSHConnection.disconnect]
    reconnect --> connect
    
    style sshConnect fill:#9C27B0,color:#fff
    style connect fill:#2196F3,color:#fff
    style alive fill:#4CAF50,color:#fff
```

### Command Execution via SSH

```mermaid
graph LR
    runCmd[main.runCommand] --> checkAlive{Connection Alive?}
    checkAlive -->|No| reconnect[main.ssh_connect]
    checkAlive -->|Yes| sshRun[ssher.SSHConnection.run_command]
    reconnect --> sshRun
    sshRun --> sshRunCmd[ssher.ssh_run_cmd]
    sshRunCmd --> exec[paramiko.exec_command]
    exec --> result[Command Result]
    
    style runCmd fill:#9C27B0,color:#fff
    style sshRun fill:#2196F3,color:#fff
```

## Reboot and Post-Reboot Flow

```mermaid
graph TD
    reboot[main.rebootFunc] --> sendReboot[main.runCommand: sudo reboot]
    sendReboot --> wait[Wait for reconnection]
    wait --> reconnect[main.ssh_connect]
    reconnect --> verify{Verify Connection}
    verify -->|Fail| retry[Retry verification]
    verify -->|Success| return[Return new SSH connection]
    
    processSection[main.processSection] --> dispatch[main.dispatchOption]
    dispatch -->|reboot option| reboot
    reboot -->|returns new SSH| updateSSH[Update SSH connection]
    updateSSH --> detectReboot[main.runBuild detects reboot]
    detectReboot --> postReboot[Process post_reboot sections]
    postReboot --> processSection
    
    style reboot fill:#f44336,color:#fff
    style postReboot fill:#FF9800,color:#fff
    style verify fill:#4CAF50,color:#fff
```

## Nested Builderdash Execution

```mermaid
graph TD
    builderdash[main.builderdash] --> checkSSH{SSH Alive?}
    checkSSH -->|No| reconnect[main.ssh_connect]
    checkSSH -->|Yes| runBuild[main.runBuild: root=False]
    reconnect --> runBuild
    
    runBuild --> parse[Parse YAML/Config]
    runBuild --> separate{Separate Sections}
    separate --> regular[Regular Sections]
    separate --> postReboot[post_reboot Sections]
    
    regular --> processSection[main.processSection]
    processSection --> dispatch[main.dispatchOption]
    
    postReboot -->|After reboot| processSection
    
    style builderdash fill:#9C27B0,color:#fff
    style runBuild fill:#2196F3,color:#fff
    style postReboot fill:#FF9800,color:#fff
```

## Module Breakdown

### main.py Functions

**Core Orchestration:**
- `main()` - Entry point
- `runBuild()` - Main build execution orchestrator
- `processInitSection()` - Processes initialization section
- `processSection()` - Processes build sections
- `dispatchOption()` - Routes options to handlers

**Instance Management:**
- `launchInstance()` - Launches instances based on provider
- `awsInstance()` - AWS EC2 instance creation
- `googleInstance()` - GCP instance creation
- `kubevirt_instance()` - KubeVirt VM creation
- `stopInstance()` - Stops running instances
- `deleteInstance()` - Deletes instances
- `saveImage()` - Saves instance as image

**SSH and Commands:**
- `ssh_connect()` - Establishes SSH connection
- `runCommand()` - Executes commands via SSH
- `rebootFunc()` - Handles instance reboots and reconnection

**File Operations:**
- `upload_files()` - Uploads files via SFTP
- `downloads()` - Downloads files
- `copyFiles()` - Copies files
- `moveFiles()` - Moves files
- `deleteFiles()` - Deletes files
- `extract()` - Extracts archives

**Package Management:**
- `repoRpms()` - Installs from repositories
- `pathRpms()` - Installs from local paths
- `npm()` - NPM package installation

**Configuration:**
- `parseConfig()` - Parses configuration files
- `safe_load_yaml_file()` - Safely loads YAML files

### kubevirt_operations.py Functions

**VM Lifecycle:**
- `create_vm_and_wait_for_ip()` - Creates VM and waits for IP
- `create_vm()` - Creates VM instance
- `delete_vm()` - Deletes VM instance
- `stop_vmi()` - Stops VirtualMachineInstance

**VM Status:**
- `get_vm()` - Retrieves VM object
- `get_vmi()` - Retrieves VMI object
- `wait_for_vmi_running()` - Waits for VMI to be running
- `extract_ip_address()` - Extracts IP from VMI

**Storage Management:**
- `generate_rendered_vm_yaml_manifest()` - Generates VM YAML
- `generate_vm_template_substitution_dictionary()` - Template substitutions
- `get_pv_name_from_pvc()` - Gets PV name from PVC
- `patch_pv_to_retain()` - Sets PV reclaim policy to Retain
- `patch_pv_to_nullify_claim_ref()` - Unbinds PV from PVC
- `wait_for_pvc_to_be_deleted()` - Waits for PVC deletion
- `wait_for_pvc_deletion_then_recreate()` - Recreates PVC after deletion
- `create_pvc_for_retained_pv()` - Creates new PVC for retained PV
- `set_retainment_of_root_volume()` - Sets root volume retention

### ssher.py Functions

**SSHConnection Class:**
- `__init__()` - Initializes connection parameters
- `connect()` - Establishes SSH connection
- `__connect_proxy()` - Connects via proxy (if configured)
- `__connect_target()` - Connects to target host
- `__proxy_open_channel_to_target()` - Opens proxy channel
- `disconnect()` - Closes all connections
- `reconnect()` - Reconnects to host
- `is_alive()` - Checks if connection is active
- `run_command()` - Executes command via SSH
- `file_upload()` - Uploads file via SFTP
- `file_download()` - Downloads file via SFTP
- `get_target_client()` - Returns target SSH client
- `get_proxy_client()` - Returns proxy SSH client

**Helper Functions:**
- `load_proxy_conf_file()` - Loads proxy configuration
- `ssh_run_cmd()` - Low-level command execution

## Key Relationships

### Most Called Functions

1. **main.runCommand** - Called by most operation functions (25+ calls)
2. **main.dispatchOption** - Central routing function (25+ operation types)
3. **main.processSection** - Processes all configuration sections
4. **ssher.SSHConnection.run_command** - All remote command execution
5. **main.runBuild** - Orchestrates entire build process

### Critical Paths

**Build Initialization:**
```
main.main → main.runBuild → main.processInitSection → 
main.Build.setup → main.launchInstance → [Provider-specific] → 
main.ssh_connect → main.processSection
```

**Command Execution:**
```
[Operation Function] → main.runCommand → 
ssher.SSHConnection.run_command → ssher.ssh_run_cmd → 
[Remote Execution]
```

**Reboot Flow:**
```
main.dispatchOption → main.rebootFunc → main.runCommand → 
[Reboot] → main.ssh_connect → [Verify] → 
main.runBuild → [Process post_reboot sections]
```

## Statistics

- **Total Functions**: 88
- **Total Call Relationships**: 116
- **Main Module Functions**: ~60
- **KubeVirt Operations**: 19
- **SSH Operations**: 9

## Notes

- The call graph shows static analysis of function calls
- Dynamic behavior (conditional calls, loops) may not be fully represented
- Some calls may be indirect (via function pointers, dynamic dispatch)
- The graph represents the structure as analyzed from source code

## Generating the Call Graph

To regenerate the call graph:

```bash
python3 scripts/generate_callgraph.py --package builderdash --out callgraph.dot --render
```

This will create:
- `callgraph.dot` - Graphviz DOT format
- `callgraph.png` - Visual representation
