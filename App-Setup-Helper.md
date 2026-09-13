The **App Setup Helper** tool guides users through enabling **Screen Recording** permissions for specified applications on macOS and consolidates permission requests into a single prompt for multiple applications. By leveraging macOS's Privacy & Security settings, this tool facilitates Screen Recording configuration to support applications such as video conferencing or screen sharing software. It utilizes native **SwiftUI** to provide an intuitive user interface that presents a single consolidated prompt for all apps listed in the `--appNames` parameter, monitors their status, and updates the display dynamically.

## Quick Start

In this example, we prompt the user to enable screen recording for both Google Chrome and Zoom, with a 5 minute timeout. To set this up, you will need:

* Configuration Profile
* Policy

### Example Configuration Profile

Below is a Managed PLIST that can be deployed through a Configuration Profile to the following domain: `tech.rocketman.appsetuphelper`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>appNames</key>
    <array>
      <string>Zoom:us.zoom.xos</string>
      <string>Chrome:com.google.chrome</string>
    </array>
    <key>title</key>
    <string>Enable Screen Recording for Apps</string>
    <key>message</key>
    <string>Screen sharing needs to be enabled for the following application(s).</string>
    <key>timeout</key>
    <integer>300</integer>
  </dict>
</plist>
```
### Example Policy
When setting up the **Launch a Tool Script** in Jamf Pro, use the following script parameters:

- **Parameter 4** (Global Options and Tool Name): `AppSetupHelper`

## Command Options

### Required Parameters

#### `--appNames [string]`
Defines the applications requiring Screen Recording permissions. Each application is specified as `"Display Name:BundleID"`, where:
- **Display Name** is the name shown to the user.
- **BundleID** is the application’s unique identifier, which can be obtained using the command `osascript -e 'id of app "App Name"'`.

- **Type**: array of strings
- **Example**:
  ```bash
  rocketman AppSetupHelper --appNames "Chrome:com.google.chrome" "Zoom:us.zoom.xos"
  ```

### Optional Parameters

#### `--title [string]`
Sets the title text for the dialog window.

- **Type**: string
- **Default**: "Enable Screen Sharing"
- **Example**:
  ```bash
  rocketman AppSetupHelper --title "Enable Screen Recording for Apps"
  ```

#### `--message [string]`
Defines the body text displayed within the dialog window.

- **Type**: string
- **Default**: "Screen sharing needs to be enabled for the following application(s)."
- **Example**:
  ```bash
  rocketman AppSetupHelper --message "Screen recording permissions are required for the following applications:"
  ```

#### `--icon [path]`
Provides the full path to an icon file to be displayed in the dialog window.

- **Type**: string
- **Default**: "/Library/Application Support/Rocketman/logo.png"
- **Example**:
  ```bash
  rocketman AppSetupHelper --icon "/Library/Application Support/Rocketman/logo.png"
  ```

#### `--domain [string]`
Specifies the domain for storing options in local or managed plists. This setting allows for persistent configuration management.

- **Type**: string
- **Default**: "tech.rocketman.appsetuphelper"
- **Example**:
  ```bash
  rocketman AppSetupHelper --domain "tech.rocketman.customdomain"
  ```

#### `--pppc [ScreenRecording|RemoteDesktop]`
Which permission the prompt walks the user through.

- **Type**: string
- **Choices**: `ScreenRecording`, `RemoteDesktop`
- **Default**: `ScreenRecording`
- **Example**:
  ```bash
  rocketman AppSetupHelper --pppc RemoteDesktop --appNames "com.example.app"
  ```

> [!IMPORTANT]
> **`RemoteDesktop` temporarily grants admin rights.** macOS only lets an administrator change the Remote Management settings, so when the console user is a standard user the tool promotes them for the duration of the prompt and demotes them again when it finishes, times out, or is cancelled.
>
> If the demotion fails, the user is **left as an administrator** and a `CRITICAL` line is written to `/var/log/tech.rocketman.rcc.log`. Check that log after deploying this mode.
>
> `ScreenRecording` does not change anyone's privileges.

The defaults for `--title` and `--message` follow this setting, so a `RemoteDesktop` prompt reads as Remote Desktop unless you override them.

#### `--timeout [integer]`
Defines the time in seconds to wait for the user to enable Screen Recording for the listed applications. After this period, the tool will exit.

- **Type**: integer
- **Default**: 300 seconds
- **Example**:
  ```bash
  rocketman AppSetupHelper --timeout 600
  ```

## Advanced Usage Example

Below is a command configuring the App Setup Helper tool with multiple applications, a customized dialog title, body message, timeout setting, and icon.

```bash
rocketman AppSetupHelper \
  --appNames "Chrome:com.google.chrome" "Zoom:us.zoom.xos" \
  --title "Enable Screen Recording for Applications" \
  --message "Please allow screen recording for the applications listed below." \
  --icon "/Library/Application Support/Rocketman/logo.png" \
  --timeout 600
```

## Behaviour worth knowing

- **Applications that are not installed are skipped silently.** If none of `--appNames` is installed, nothing is shown and the run finishes successfully — there is nothing to grant.
- **A timeout is reported as a failure.** If the user does not finish before `--timeout`, the run exits with a non-zero status and the Jamf policy shows a failure.
- **The defaults for `--title` and `--message` follow `--pppc`**, so a Remote Desktop prompt reads as Remote Desktop unless you override them.

## CAUTION

- When running this tool through **Terminal** for testing purposes, it will require Terminal to have *Full Disk Access*. This is because Terminal is technically executing the tool. However, if deployed more commonly through a Jamf Policy, this won't be an issue because Jamf Pro already has the required PPPC profile to run with full disk access.

## JSON Scheme

```json
{
  "title": "App Setup Helper (tech.rocketman.appsetuphelper)",
  "description": "A tool that guides users through the process of enabling Screen Recording on their Macs.",
  "properties": {
    "appNames": {
      "title": "App Names",
      "description": "The Display Name and Bundle ID of the app(s) that you want the user to enable screen sharing for. This is done by defining both the display name that will be shown and the bundle ID of the app, separated by a colon. Note, this parameter can be used multiple times to define multiple applications.",
      "property_order": 1,
      "type": "array",
      "items": {
        "type": "string",
        "title": "Application Name",
        "default": "Google Chrome:com.google.chrome"
      }
    },
    "title": {
      "title": "Dialog Title",
      "description": "The Title in the window that the user sees",
      "property_order": 2,
      "type": "string",
      "default": "Enable Screen Sharing"
    },
    "message": {
      "title": "Dialog Message",
      "description": "The body text of the dialog window",
      "property_order": 3,
      "type": "string",
      "default": "Screen sharing needs to be enabled for the following application(s)."
    },
    "icon": {
      "title": "Dialog Icon Path",
      "description": "Full path to the icon added to the window",
      "property_order": 4,
      "type": "string",
      "default": "/Library/Application Support/Rocketman/logo.png"
    },
    "pppc": {
      "title": "Permission",
      "description": "Which permission the prompt walks the user through: ScreenRecording (default) or RemoteDesktop. RemoteDesktop temporarily promotes a standard console user to administrator for the duration of the prompt.",
      "type": "string",
      "enum": [
        "ScreenRecording",
        "RemoteDesktop"
      ],
      "default": "ScreenRecording",
      "property_order": 5
    },
    "timeout": {
      "title": "Dialog Timeout",
      "description": "Time in seconds to wait for the user to enable screen recording before timing out.",
      "property_order": 7,
      "type": "integer",
      "default": 300
    }
  },
  "required": [
    "appNames"
  ]
}
```
