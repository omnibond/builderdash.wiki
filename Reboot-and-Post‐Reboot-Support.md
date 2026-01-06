# Reboot and Post-Reboot Support

## Overview
Added support for rebooting instances during build execution and automatically executing post-reboot instructions after reconnection.

## Changes

### 1. Enhanced Reboot Functionality (`rebootFunc`)
- **SSH Connection Verification**: After reconnecting post-reboot, the function now verifies the connection is active and working by:
  - Checking if the connection is alive using `is_alive()`
  - Running a test command to ensure the connection can execute commands
  - Retrying verification up to 3 times if needed
- **Connection Return**: Returns the new SSH connection object so callers can use the updated connection
- **Improved Error Handling**: Better logging and retry logic for connection failures

### 2. Post-Reboot Section Processing
- **New Section Type**: Added support for `post_reboot` sections in YAML configuration files
- **Automatic Detection**: When a reboot occurs during regular section processing, the system automatically detects it and processes any `post_reboot` sections after all regular sections complete
- **Nested Builderdash Support**: When `builderdash` is called with a file containing only `post_reboot` sections (e.g., `post_reboot.yaml`), those sections are automatically processed, assuming a reboot occurred in the parent context

### 3. SSH Connection Propagation
- **Return Value Updates**: Modified `dispatchOption`, `processSection`, `builderdash`, and `runBuild` to properly return and propagate SSH connections
- **Connection Updates**: When a reboot occurs, the new SSH connection is automatically propagated through the call stack so nested operations use the correct connection

### 4. Enhanced Error Handling
- **SSH Session Recovery**: Added automatic reconnection and retry logic in `runCommand` when SSH sessions become inactive
- **Connection Validation**: Added connection health checks in `builderdash` before executing nested builderdash scripts

## Usage

### Basic Reboot
```yaml
- build:
  - commands:
    - echo "Before reboot"
  - reboot: true
  - commands:
    - echo "After reboot"
```

### Post-Reboot Sections
```yaml
- build:
  - commands:
    - echo "Installing kernel"
  - reboot: true
  - saveimage: 
      'true': ''
  - deleteinstance: true

- post_reboot:
  - commands:
    - echo "Post-reboot setup"
  - commands:
    - echo "Verifying kernel version"
```

### Nested Post-Reboot File
```yaml
- build:
  - builderdash:
    - base.yaml
  - builderdash:
    - transfer.yaml
  - reboot: true
  - builderdash:
    - post_reboot.yaml  # This file contains only post_reboot sections
```

## Technical Details

### Connection Flow
1. When `reboot` option is executed, `rebootFunc` is called
2. Reboot command is sent to the instance
3. System waits for instance to come back online (default: 180 seconds)
4. New SSH connection is established and verified
5. Connection is returned and propagated up the call stack
6. `runBuild` detects the connection change and marks `reboot_occurred = True`
7. After all regular sections complete, `post_reboot` sections are processed

### Verification Process
The reboot function performs a multi-step verification:
1. Checks connection is alive using `is_alive()`
2. Executes a test command (`echo 'SSH connection test'`)
3. Retries up to 3 times if verification fails
4. Only returns connection if verification succeeds

### Error Recovery
- If SSH session becomes inactive during command execution, `runCommand` automatically:
  - Detects the SSHException
  - Reconnects to the instance
  - Retries the command with the new connection

## Configuration Parameters

### `rebootFunc` Parameters
- `connection_delay`: Time to wait before attempting reconnection (default: 180 seconds)
- `retry_limit`: Maximum number of reconnection attempts (default: 5)
- `verification_retry_limit`: Maximum number of verification attempts (default: 3)

## Backward Compatibility
- All changes are backward compatible
- Existing configurations without `post_reboot` sections continue to work as before
- The `reboot` option behavior is unchanged, except it now properly returns the new connection

