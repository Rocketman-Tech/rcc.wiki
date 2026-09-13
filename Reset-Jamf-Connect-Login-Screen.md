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

## Important Notes

- **User Check**: This tool performs a safety check to ensure it only runs if a user is logged in. If no user is logged in, the tool exits with an error.
- **Exemption Criteria**: If the currently logged-in user is an exempted user or has a user ID of 500 or lower, the reset does not occur.
- **An exempted Mac reports a failed policy.** Skipping is signalled with a non-zero exit, so a Jamf policy scoped across a mixed fleet shows failures for the machines that were deliberately left alone. Read the reason in `/var/log/tech.rocketman.rcc.log` before treating one as a problem.
- **Command Requirement**: The tool uses the command `/usr/local/bin/authchanger -reset` to remove Jamf Connect and revert to the macOS login screen.

## JSON Scheme

```json
{
  "title": "Reset Jamf Connect Login Screen (tech.rocketman.resetJamfConnectLoginScreen)",
  "description": "Reverts the login window from Jamf Connect back to the native macOS login, unless the logged-in user is exempted.",
  "properties": {
    "exceptions": {
      "title": "Exceptions",
      "description": "Usernames that must never trigger the reset. Matched exactly, and case-sensitively, against the logged-in user.",
      "type": "array",
      "items": {
        "type": "string",
        "title": "Username"
      },
      "property_order": 1
    }
  }
}
```
