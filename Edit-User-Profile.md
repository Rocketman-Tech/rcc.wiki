# Edit User Profile

The **Edit User Profile** tool facilitates user selection of a building, department, or both, based on the information available in Jamf Pro. This tool simplifies the configuration process by presenting users with a dialog box to make their selections, which are then updated in Jamf Pro.

## Quick Start

To quickly prompt users for their building and department, use the following command:

### Example Command

```bash
rocketman EditUserProfile \
  --clientId "YOUR_CLIENT_ID" \
  --clientSecret "YOUR_CLIENT_SECRET" \
  --title "Please select your Building and Department" \
  --description "In order for IT to provide you with the applications and configurations you need, we need you to select your Building and your Department. If you need help, contact your hiring manager." \
  --selection both
```

This command will:
1. Retrieve available buildings and/or departments from Jamf Pro using the provided API credentials.
2. Display a dialog box prompting the user to select from the options.
3. Update the user's building and department information in Jamf Pro.

## Command Options

### Required Parameters

#### `--clientId [string]`
Specifies the Jamf API Client ID for authentication.

- **Type**: string
- **Required**: Yes
- **Example**:
  ```bash
  rocketman --clientId "YOUR_CLIENT_ID"
  ```

#### `--clientSecret [string]`
Specifies the Jamf API Client Secret for authentication.

- **Type**: string
- **Required**: Yes
- **Example**:
  ```bash
  rocketman --clientSecret "YOUR_CLIENT_SECRET"
  ```

### Optional Parameters

#### `--domain [string]`
Defines the domain for options set in local or managed plists.

- **Type**: string
- **Default**: `tech.rocketman.edituserprofile`
- **Example**:
  ```bash
  rocketman --domain "custom.domain.selectTool"
  ```

#### `--logo [path]`
Specifies the file path to a logo to display in the dialog.

- **Type**: string
- **Default**: None
- **Example**:
  ```bash
  rocketman --logo /path/to/logo.png
  ```

#### `--title [string]`
Sets the title of the dialog window that the user sees.

- **Type**: string
- **Default**: `Gathering Company Information`
- **Example**:
  ```bash
  rocketman --title "Select Your Location and Department"
  ```

#### `--description [string]`
Defines the description text displayed in the dialog.

- **Type**: string
- **Default**: `Please provide the following information.`
- **Example**:
  ```bash
  rocketman --description "Select the options that apply to your work location."
  ```

#### `--width [string]`
Specifies the width of the dialog box.

- **Type**: string
- **Default**: `615`
- **Example**:
  ```bash
  rocketman --width 800
  ```

#### `--height [string]`
Specifies the height of the dialog box.

- **Type**: string
- **Default**: `300`
- **Example**:
  ```bash
  rocketman --height 500
  ```

#### `--selection [building | department | both]`
Determines whether the user selects a building, department, or both.

- **Type**: string
- **Choices**: `building`, `department`, `both`
- **Default**: `both`
- **Example**:
  ```bash
  rocketman --selection building
  ```

#### `--simulate`
Enables simulation mode, which prevents sending updates to Jamf Pro.

- **Type**: flag
- **Default**: False
- **Example**:
  ```bash
  rocketman --simulate
  ```

## Required API Permissions

The Jamf Pro API Roles and Clients used with **Update User Info** must have the following permissions to ensure proper functionality:

- **Read Buildings**
- **Read Departments**

Ensure that these permissions are assigned to your API client configuration in Jamf Pro prior to executing the tool.

## Advanced Usage Example

To create a fully customized dialog box for building and department selection, including logo and window size adjustments:

```bash
rocketman EditUserProfile \
  --clientId "YOUR_CLIENT_ID" \
  --clientSecret "YOUR_CLIENT_SECRET" \
  --logo "/path/to/company_logo.png" \
  --title "Select Your Building and Department" \
  --description "Choose the most appropriate options to ensure correct configuration." \
  --width 800 \
  --height 500 \
  --selection both
```

## Important Notes

- **Simulation Mode**: Use `--simulate` for testing the dialog configuration without affecting Jamf Pro data.
