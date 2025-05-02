The **Temporary Admin** tool grants users temporary administrative rights. Designed to enhance security and automate privilege elevation, this tool is integrated with Self Service policies, allowing users to self-manage administrative access for a limited time while logging access and maintaining security controls.

## Quick Start
In this example setup, we will set up Temporary Admin on Request by assigning them to a Static Group. Once running the tool from Self Service, they will be prompted for a reason they need admin access, then will be granted admin access for 5 minutes. Once it's complete, it will remove the user from the group so they can only run it once. In order to setup this workflow you will need:

- Configuration Profile
- API Role and Client
- Static Group
- Policy

### Example Static Group
Create a static group with the name Temporary Admin Privileges (or whatever name you like). You will need to define this value in the removeGroup key, and scope the Policy to this group. 

### Example Configuration Profile

Below is a basic managed plist that can be deployed through a Configuration Profile to the following domain: `tech.rocketman.tempadmin`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>action</key>
    <string>promote</string>
    <key>timeMin</key>
    <integer>5</integer>
    <key>askReason</key>
    <string>Please state your reason for needing admin rights.</string>
    <key>removeGroup</key>
    <string>Temporary Admin Privileges</string>
  </dict>
</plist>
```

### Example API Role and Client

Create an API Client with a Role that has the following permissions:

- Update Static Computer Groups
- Read Static Computer Groups
- Create Computers

### Example Policy
Create a Self Service Policy scoped to the Static Group you created. When setting up the **Launch a Tool Script** in Jamf Pro, use the following script parameters:

#### Jamf Pro Script Parameters

- **Parameter 4** (Global Options and Tool Name): `TemporaryAdmin`
- **Parameter 5** (Tool-Specific Option): `--clientId YOUR_CLIENT_ID`
- **Parameter 6** (Tool-Specific Option): `--clientSecret YOUR_CLIENT_SECRET`

> **IMPORTANT:** Never include sensitive information such as `clientId` or `clientSecret` in the **configuration profile**, as these will be stored in plaintext. Always place this data in Jamf Pro’s script parameter fields.

## Command Options

### Required Parameters

No parameters are strictly required. However, configuring `--action promote` or `--action demote` is recommended for clarity.

### Optional Parameters

#### `--timeMin [int]`
Specifies the duration of admin rights in minutes.

- **Type**: integer
- **Default**: 5 minutes
- **Example**:
  ```bash
  --timeMin 30
  ```

#### `--askReason [string]`
Prompts the user with a custom question to justify their need for admin rights. The reason is logged for auditing purposes.

- **Type**: string
- **Default**: None (no prompt is shown unless specified)
- **Example**:
  ```bash
  --askReason "Please state your reason for needing admin rights."
  ```

#### `--action [promote|demote]`
Defines the action for the tool, either to `promote` to admin or `demote` to revoke admin rights.

- **Type**: string
- **Choices**: `promote`, `demote`
- **Default**: `promote`
- **Example**:
  ```bash
  --action demote
  ```

#### `--removeGroup [string]`
Specifies the name of a static group from which the user will be removed after receiving admin rights, restricting future access.

- **Type**: string
- **Example**:
  ```bash
  --removeGroup "Temporary Admin Privileges"
  ```

#### `--clientId [string]` and `--clientSecret [string]`
Jamf API credentials are required if `--removeGroup` or `--uploadLog` is used to authenticate and perform group modifications or log uploads.

- **Type**: string
- **Required**: Yes, if using `--removeGroup` or `--uploadLog`
- **Permissions**: Create a New API Role with the following permissions:
    - Update Static Computer Groups
    - Read Static Computer Groups
    - Create Computers
- **Example**:
  ```bash
  --clientId "YourClientID" \
  --clientSecret "YourClientSecret"
  ```

#### `--domain [string]`
Specifies the domain for setting options in local or managed plists.

- **Type**: string
- **Default**: `tech.rocketman.tempadmin`
- **Example**:
  ```bash
  --domain "tech.rocketman.customdomain"
  ```

#### `--logo [path]`
Path to a logo file for use in dialog boxes, useful for branding.

- **Type**: string
- **Example**:
  ```bash
  --logo /path/to/logo.png
  ```

#### `--width [string]` and `--height [string]`
Sets the width and height of dialog boxes for customized user prompts.

- **Type**: string
- **Default**: Width `615`, Height `300`
- **Example**:
  ```bash
  --width 800 \
  --height 400
  ```

#### `--simulate`
Enables preview mode, allowing users to view potential changes without applying them, which is useful for testing.

- **Type**: boolean flag
- **Example**:
  ```bash
  --simulate
  ```

### Optional Upload Log Parameters

#### `--uploadLog [sharepoint | s3 | gcs]`

Defines the upload destination for logs collected during the admin session.

* **Type**: string
* **Choices**: `sharepoint`, `s3`, `gcs`
* **Example**:

  ```bash
  rocketman TemporaryAdmin --uploadLog gcs
  ```

#### `--filePaths [list of strings]`

Absolute paths of log files to include in the upload bundle.

* **Type**: array
* **Required**: Yes, when `--uploadLog` is set
* **Example**:

  ```bash
  --uploadLog s3 --filePaths /var/log/jamf.log /var/log/install.log
  ```

#### `--bucketName [string]`

Destination bucket name for `s3` or `gcs` uploads.

* **Type**: string
* **Required**: Yes for `s3` or `gcs`
* **Example**:

  ```bash
  --bucketName my-logs-bucket
  ```

#### `--awsRegion [string]`

AWS region of the S3 bucket.

* **Type**: string
* **Required**: Yes for `s3`
* **Example**:

  ```bash
  --awsRegion us-east-1
  ```

#### `--sharepointSiteUrl [string]`

SharePoint site URL for `sharepoint` uploads.

* **Type**: string
* **Required**: Yes for `sharepoint`
* **Example**:

  ```bash
  --sharepointSiteUrl https://contoso.sharepoint.com/sites/logs
  ```

#### `--uploadName [string]`

Filename for the ZIP archive containing the logs.

* **Type**: string
* **Default**: `upload-zip`
* **Example**:

  ```bash
  --uploadName admin-session-logs
  ```

#### `--maxFileSize [int]`

Maximum allowed size (MB) per file in the upload bundle.

* **Type**: integer
* **Default**: 50
* **Example**:

  ```bash
  --maxFileSize 100
  ```

#### `--uploadClientId [string]`

Client ID or Access Key for the Upload Jamf Logs tool.

* **Type**: string
* **Required**: Yes when `--uploadLog` is set
* **Example**:

  ```bash
  --uploadClientId YOUR_UPLOAD_TOOL_CLIENT_ID
  ```

#### `--uploadClientSecret [string]`

Client Secret, Auth Token, or credentials path for the Upload Jamf Logs tool.

* **Type**: string
* **Required**: Yes when `--uploadLog` is set
* **Example**:

  ```bash
  --uploadClientSecret /path/to/credentials.json
  ```

## Advanced Usage Example

Below is an advanced managed plist that can be deployed through a Configuration Profile to the following domain: `tech.rocketman.tempadmin`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>action</key>
    <string>promote</string>
    <key>timeMin</key>
    <integer>5</integer>
    <key>askReason</key>
    <string>Please state your reason for needing admin rights.</string>
    <key>removeGroup</key>
    <string>Temporary Admin Privileges</string>

    <!-- Jamf API credentials for group modifications -->
    <key>clientId</key>
    <string>YOUR_JAMF_CLIENT_ID</string>
    <key>clientSecret</key>
    <string>YOUR_JAMF_CLIENT_SECRET</string>

    <!-- Upload Jamf Logs integration -->
    <key>uploadLog</key>
    <string>gcs</string>            <!-- one of "sharepoint", "s3", or "gcs" -->
    <key>bucketName</key>
    <string>rcc-logs</string>       <!-- for S3 or GCS -->
    <key>uploadClientId</key>
    <string>YOUR_UPLOAD_TOOL_CLIENT_ID</string>
    <key>uploadClientSecret</key>
    <string>/path/to/credentials.json</string>  <!-- for GCS or S3 secret key -->
    <key>filePaths</key>
    <array>
      <string>/var/log/jamf.log</string>
      <string>/var/log/rocketman.log</string>
    </array>
    <key>uploadName</key>
    <string>admin-session-logs</string>
    <key>maxFileSize</key>
    <integer>50</integer>           <!-- max MB per file -->

    <!-- Optional for SharePoint or S3 -->
    <key>sharepointSiteUrl</key>
    <string>https://contoso.sharepoint.com/sites/logs</string>
    <key>awsRegion</key>
    <string>us-east-1</string>
  </dict>
</plist>
```

## Important Notes

- **Jamf API Credentials**: `--clientId` and `--clientSecret` are required when using `--removeGroup` or `--uploadLog`.
- **Terminal Access**: Terminal is blocked by default during the temporary admin period to prevent unauthorized command-line access.

## Suggestions

- Use the `--simulate` flag to test configurations before applying them in a live environment.
- Deploy a **configuration profile** that locks key System Preferences panels during temporary admin periods. Scope it to the **Temporary Admin static group** so restrictions apply when users are added and lift when they're removed.

## Advanced Dialog Customization

- Append `--dialogArgs` to the end of your command, followed by any additional swiftDialog options.

  **For more details, see our [Customizing swiftDialog](./Customizing-swiftDialog) guide.**