The **User Privilege Management** tool provides control over user privileges on macOS devices. It enables administrators to promote a standard user to an admin or demote an admin to a standard user. This tool allows targeting of specific user accounts and the exclusion of others, providing flexibility and precise control over account privileges.

## Example Usage

The following example targets the specified user, `john_doe`, and promotes them to an admin.

Jamf Policy Script Parameters:

<img width="539" alt="image" src="https://github.com/user-attachments/assets/34ad90dd-b71c-439c-9bf1-ce4f5ac5660c">

Accompanying configuration profile:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>action</key>
    <string>promote</string>
    <key>username</key>
    <string>john_doe</string>
  </dict>
</plist>

## Command Options

### Required Parameters

#### `--action [promote | demote]`
Specifies the action to be performed on the target user. Choose `promote` to elevate a user to admin status, or `demote` to reduce a user to standard status.

- **Type**: string (choice of `promote` or `demote`)
- **Required**: Yes
- **Example**:
  ```bash
  UserPrivilegeManagement --action demote
  ```

### Optional Parameters

#### `--domain [string]`
Specifies a domain for configuration settings when used with local or managed `.plist` files. 

- **Type**: string
- **Default**: `"tech.rocketman.userprivilegemanagement"`
- **Example**:
  ```bash
  UserPrivilegeManagement --domain "custom.domain.privilege"
  ```

#### `--username [USERNAME]`
Defines the specific user account to be targeted by the action. If omitted, the tool will act on the currently logged-in user.

- **Type**: string
- **Default**: Currently logged-in user
- **Example**:
  ```bash
  UserPrivilegeManagement --action promote --username alice
  ```

#### `--excludes [USER1 USER2 ...]`
Lists one or more usernames to exclude from the action, helping prevent inadvertent privilege changes on critical accounts such as "backdoor admin."

- **Type**: array of strings
- **Default**: None
- **Example**:
  ```bash
  UserPrivilegeManagement --action demote --excludes backdoor_admin service_account
  ```

## Examples

### Demote the currently logged-in user to a standard user
This command demotes the currently active user to a standard role, ensuring the user is not left with admin privileges if they are already in a standard user state.

```bash
UserPrivilegeManagement --action demote
```

### Promote a specific user to an admin
This command targets `john_doe` and promotes their account to admin.

```bash
UserPrivilegeManagement --action promote --username john_doe
```

### Demote the currently logged-in user while excluding specific accounts
This example demotes the currently logged-in user but excludes the `backdoor_admin` and `special_account` from demotion to avoid losing necessary admin privileges on these accounts.

```bash
UserPrivilegeManagement --action demote --excludes backdoor_admin special_account
```

## Important Notes

- If the `--username` flag is omitted, the tool will act on the currently logged-in user.
- Use the `--excludes` option cautiously to prevent unintended demotion or promotion of critical accounts.

## Behaviour worth knowing

- **An excluded user is a deliberate no-op, and reports success.** `--excludes` skips the account and exits 0, so a Jamf policy shows success rather than a failure. The reason is written to `/var/log/tech.rocketman.rcc.log`.
- **Promoting someone who is already an admin, or demoting someone who is not, does nothing and also reports success.** Neither case is treated as an error.
- **The change is verified before the tool exits.** After adjusting the group it re-checks membership for a few seconds; if the change has not taken effect it exits non-zero. On a Mac where directory services are slow to update, that surfaces as a failed policy even though the change eventually lands.
- **Demoting a user who is currently logged in does not end their session.** They keep their existing admin rights in that session until they log out and back in — standard macOS behaviour.

## JSON Scheme

```json
{
  "title": "User Privilege Management (tech.rocketman.userprivilegemanagement)",
  "description": "Promotes or demotes a local user account between standard and administrator.",
  "properties": {
    "action": {
      "title": "Action",
      "description": "Whether to promote the account to administrator or demote it to standard.",
      "type": "string",
      "enum": [
        "promote",
        "demote"
      ],
      "property_order": 1
    },
    "username": {
      "title": "Username",
      "description": "Account to act on. When omitted, the currently logged-in user is used.",
      "type": "string",
      "property_order": 2
    },
    "excludes": {
      "title": "Excluded Users",
      "description": "Accounts that must never be promoted or demoted. An excluded account is skipped and the run still reports success.",
      "type": "array",
      "items": {
        "type": "string",
        "title": "Username"
      },
      "property_order": 3
    }
  },
  "required": [
    "action"
  ]
}
