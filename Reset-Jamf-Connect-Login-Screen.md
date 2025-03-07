# Reset Jamf Connect Login Screen

The **Reset Jamf Connect Login Screen** tool reverts the login screen from Jamf Connect back to the macOS native login screen. This reset is essential for user experience and security, especially when granting full administrator access to accounts through Jamf Connect, as it helps prevent unintended admin access by other users.

## Quick Start

To reset the Jamf Connect login screen, use the following command. This example excludes specific usernames from triggering the reset.

### Example Command

```bash
rocketman ResetJamfConnectLoginScreen \
  --exceptions jamfsupport mfe test admin
```

This command:
1. Checks if a user is logged in and if they are on the exemptions list (such as backdoor or support accounts).
2. If the conditions are met, it resets the Jamf Connect login screen to the default macOS login screen.

## Command Options

### Required Parameters

None. This tool can run without specifying optional parameters.

### Optional Parameters

#### `--domain [string]`
Specifies the domain for settings in a plist.

- **Type**: string
- **Default**: "tech.rocketman.resetJamfConnectLoginScreen"
- **Example**:
  ```bash
  rocketman ResetJamfConnectLoginScreen --domain "com.example.resetJamfLoginScreen"
  ```

#### `--exceptions [usernames]`
Defines a list of usernames that are exempt from triggering the reset. If the current logged-in user is on this list, the tool will exit without making changes. This is useful for exempting service or admin accounts from resets.

- **Type**: list of strings
- **Default**: None
- **Example**:
  ```bash
  rocketman ResetJamfConnectLoginScreen --exceptions jamfsupport mfe test admin
  ```

#### `--simulate`
Runs the tool in simulation mode, displaying the actions that would be performed without applying any changes. This is useful for testing or validating commands without affecting the system state.

- **Type**: flag
- **Default**: Disabled
- **Example**:
  ```bash
  rocketman ResetJamfConnectLoginScreen --simulate
  ```

## Important Notes

- **User Check**: This tool performs a safety check to ensure it only runs if a user is logged in. If no user is logged in, the tool exits with an error.
- **Exemption Criteria**: If the currently logged-in user is an exempted user or has a user ID less than 500, the reset does not occur.
- **Command Requirement**: The tool uses the command `/usr/local/bin/authchanger -reset` to remove Jamf Connect and revert to the macOS login screen.
