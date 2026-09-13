This tool sets a macOS user account's picture — the image shown at the login window and in System Settings. It can target the user currently logged in, or a specific account by short name.

## Command Options

`rocketman SetUserIcon`

### Required Parameters

#### `--icon [string]`
Path to the image to use as the account picture.

- **Type**: string
- **Example**:
  ```bash
  --icon "/Library/Application Support/YourOrg/user-icon.png"
  ```

### Optional Parameters

You will normally set one of the two targeting options below. If both are supplied, `--targetLoggedInUser` wins.

#### `--targetLoggedInUser [true|false]`
Applies the picture to the user currently logged in.

- **Type**: boolean
- **Default**: `false`
- **Example**:
  ```bash
  --targetLoggedInUser true
  ```

#### `--targetUsername [string]`
Applies the picture to a specific account, by short name.

- **Type**: string
- **Example**:
  ```bash
  --targetUsername "jappleseed"
  ```

#### `--domain [string]`
Specifies the domain for setting options in local or managed plists.

- **Type**: string
- **Default**: `tech.rocketman.setusericon`
- **Example**:
  ```bash
  --domain "tech.rocketman.customdomain"
  ```

## JSON Scheme

```json
{
  "title": "Set User Icon (tech.rocketman.setusericon)",
  "description": "Sets a macOS user account's picture, for either the logged-in user or a specified account.",
  "properties": {
    "icon": {
      "title": "Icon Path",
      "description": "Path to the image file to set as the account picture.",
      "type": "string",
      "property_order": 1
    },
    "targetLoggedInUser": {
      "title": "Target Logged-In User",
      "description": "Applies the picture to the user currently logged in. Takes precedence over Target Username.",
      "type": "boolean",
      "default": false,
      "property_order": 2
    },
    "targetUsername": {
      "title": "Target Username",
      "description": "Applies the picture to a specific account, by short name.",
      "type": "string",
      "property_order": 3
    }
  },
  "required": [
    "icon"
  ]
}
```
