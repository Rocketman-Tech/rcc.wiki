This tool displays a countdown dialog and blocks execution until the timer runs out. Use it ahead of a disruptive action — a reboot, an upgrade, a forced logout — so the person using the Mac gets a visible, unmissable warning first, and the rest of your policy only continues once the countdown finishes.

Because the tool blocks, anything you place after it in the same policy runs only after the warning period has elapsed.

## Command Options

`rocketman WarningTimer`

### Required Parameters

#### `--warningTime [integer]`
How long the timer stays on screen, in minutes.

- **Type**: integer
- **Example**:
  ```bash
  --warningTime 15
  ```

#### `--warningTitle [string]`
The dialog's title.

- **Type**: string
- **Example**:
  ```bash
  --warningTitle "Your Mac will restart soon"
  ```

#### `--warningDescription [string]`
The dialog's body text. Use the placeholder `%%WARNINGTIME%%` anywhere in the text and it is replaced with the value of `--warningTime`, so the message and the countdown can never disagree.

- **Type**: string
- **Example**:
  ```bash
  --warningDescription "Please save your work. This Mac will restart in %%WARNINGTIME%% minutes."
  ```

### Optional Parameters

#### `--icon [string]`
Path to a custom icon shown in the dialog.

- **Type**: string
- **Example**:
  ```bash
  --icon "/Library/Application Support/YourOrg/logo.png"
  ```

#### `--acknowledgementMessage [string]`
Adds a dismiss button with this label. Leave it unset for a warning that cannot be dismissed early.

- **Type**: string
- **Example**:
  ```bash
  --acknowledgementMessage "I understand"
  ```

#### `--domain [string]`
Specifies the domain for setting options in local or managed plists.

- **Type**: string
- **Default**: `tech.rocketman.warningtimer`
- **Example**:
  ```bash
  --domain "tech.rocketman.customdomain"
  ```

## JSON Scheme

```json
{
  "title": "Warning Timer (tech.rocketman.warningtimer)",
  "description": "Displays a countdown dialog and blocks execution until the timer finishes, so a disruptive action is always preceded by a visible warning.",
  "properties": {
    "warningTime": {
      "title": "Warning Time",
      "description": "How long the timer stays active, in minutes.",
      "type": "integer",
      "property_order": 1
    },
    "warningTitle": {
      "title": "Warning Title",
      "description": "Title text shown in the dialog.",
      "type": "string",
      "property_order": 2
    },
    "warningDescription": {
      "title": "Warning Description",
      "description": "Body text for the dialog. Use %%WARNINGTIME%% as a placeholder for the warning time in minutes.",
      "type": "string",
      "property_order": 3
    },
    "icon": {
      "title": "Icon",
      "description": "Path to a custom icon file shown in the dialog.",
      "type": "string",
      "property_order": 4
    },
    "acknowledgementMessage": {
      "title": "Acknowledgement Message",
      "description": "Label for an optional dismiss button. Leave empty for a warning that cannot be dismissed early.",
      "type": "string",
      "property_order": 5
    }
  },
  "required": [
    "warningTime",
    "warningTitle",
    "warningDescription"
  ]
}
```
