# Secure Token Sharing Tool

Formerly called `FileVault User Enablement`

The **Secure Token Sharing** Tool allows Jamf Admins to grant a secure token to a user in a variety of ways.

## Quick Start

### Example Command

```bash
rocketman SecureTokenSharingTool \
  --secureTokenHolder dXNlcm5hbWU6cGFzc3dvcmQ= PromptUser \
  --grantSecureToken dXNlcm5hbWU6cGFzc3dvcmQ= PromptUser
```

This command:
1. Identifies an account holding a Secure Token using Base64-encoded credentials or `PromptUser` for interactive authentication.
2. Grants Secure Tokens to designated accounts

## Command Options

### Required Parameters

#### `--secureTokenHolder [LAPS | Base64 | PromptUser]`
Specifies one or more accounts that hold a Secure Token, necessary for enabling token distribution.

The `Base64` option requires credentials in the format `username:password` encoded in Base64.

If you’re uncertain which account holds a valid Secure Token, you can list multiple accounts, and the system will check each in order until it finds one with the correct permissions.

Adding `PromptUser` as the final "last resort" option is a practical fallback—this will prompt the user for authentication if no specified accounts have a valid token.

- **Type**: array
- **Default**: None
- **Example**:
  ```bash
  rocketman --secureTokenHolder LAPS dXNlcm5hbWU6cGFzc3dvcmQ= PromptUser
  ```

#### `--grantSecureToken [LAPS | Base64 | PromptUser]`
Designates one or more accounts to receive a Secure Token.

The `Base64` option requires credentials in the format `username:password` encoded in Base64.

- **Type**: array
- **Default**: None
- **Example**:
  ```bash
  rocketman --grantSecureToken LAPS dXNlcm5hbWU6cGFzc3dvcmQ= PromptUser
  ```

### Optional Parameters

#### `--basicAuth [Base64]`
Provides Base64-encoded API credentials for authentication, required if using the `LAPS` method for Secure Token distribution.

The `Base64` option requires credentials in the format `username:password` encoded in Base64.

- **Type**: string
- **Required**: Yes, if `LAPS` is used
- **Example**:
  ```bash
  rocketman --basicAuth dXNlcm5hbWU6cGFzc3dvcmQ=
  ```

#### `--LAPSExtensionAttribute [string]`
Specifies the extension attribute where the Local Administrator Password Solution (LAPS) password is stored.

- **Type**: string
- **Required**: Yes, for `LAPS`
- **Example**:
  ```bash
  rocketman --LAPSExtensionAttribute "Attribute Name"
  ```

#### `--LAPSUsername [string]`
Sets the username of the LAPS account on the device, needed for LAPS-based authentication.

- **Type**: string
- **Required**: Yes, if using `LAPS`
- **Example**:
  ```bash
  rocketman --LAPSUsername "username"
  ```

### User Interaction Options

#### `--dialogTitle [string]`
Sets the title of the dialog box presented to the user during authentication.

- **Type**: string
- **Default**: None
- **Example**:
  ```bash
  rocketman --dialogTitle "Secure Token Grant"
  ```

#### `--dialogText [string]`
Specifies custom text to display within the user prompt dialog.

- **Type**: string
- **Default**: None
- **Example**:
  ```bash
  rocketman --dialogText "Please authenticate to grant a secure token."
  ```

#### `--dialogLogo [path]`
Indicates the file path for a logo image to display in the dialog, for branding or identification purposes.

- **Type**: string
- **Default**: None
- **Example**:
  ```bash
  rocketman --dialogLogo /path/to/logo.png
  ```
#### `--domain [string]`
Specifies the domain for setting options in local or managed plists.

- **Type**: string
- **Default**: `tech.rocketman.securetokensharingtool`
- **Example**:
  ```bash
  --domain "tech.rocketman.customdomain"
  ```


## Advanced Usage Example

The following example includes all parameters to enable Secure Token distribution with customized dialog options and LAPS-based configuration:

```bash
rocketman SecureTokenSharingTool \
  --secureTokenHolder LAPS dXNlcm5hbWU6cGFzc3dvcmQ= PromptUser \
  --grantSecureToken LAPS dXNlcm5hbWU6cGFzc3dvcmQ= PromptUser \
  --basicAuth dXNlcm5hbWU6cGFzc3dvcmQ= \
  --LAPSExtensionAttribute "My Secret Extension Attribute" \
  --LAPSUsername LAPSAccountUsername \
  --dialogTitle "Secure Token Grant" \
  --dialogText "Please authenticate to grant a secure token." \
  --dialogLogo /path/to/logo.png
```

## Important Notes

- Ensure a valid Secure Token holder is specified; without this, Secure Token granting will fail.
- Use configuration `.plist` files for enhanced security and organizational consistency, especially when storing sensitive credentials.
