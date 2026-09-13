The **Rename Computer** tool programmatically renames macOS computers based on a customizable naming scheme. This tool retrieves system and configuration data, applies user-defined formatting, and sets the new computer name using Jamf.

## Quick Start

This quick start guide will show you how to programmatically rename the computer with the first 6 characters of the Serial Number, followed by a dash, followed by the first 8 characters of their Local Username, all in uppercase. 

For example, a computer might be renamed to `C02XY1234-JDOE`.

To do this, we will need to create the following: 

- Configuration Profile
- Policy

### Example Configuration Profile
Below is a Managed PLIST that can be deployed through a Configuration Profile to the following domain: `tech.rocketman.rename`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>computerName</key>
    <string>%SERIAL:6%-%LOCALUSERNAME:8%</string>
    <key>case</key>
    <string>upper</string>
  </dict>
</plist>
```

### Example Policy
hen setting up the **Launch a Tool Script** in Jamf Pro, use the following script parameters:

- **Parameter 4 (Global Options and Tool Name)**:  
  ```bash
  RenameComputer
  ```

## Command Options

### Required Parameters

#### `--computerName`
Specifies the naming scheme for the computer. Tokens are written between percent signs — for example `%SERIAL%` — and are replaced with values collected from the Mac itself or from its Jamf record. Anything that is not a recognised token is kept as literal text.

- **Type**: string
- **Required**: Yes
- **Example**:
  ```bash
  rocketman RenameComputer --computerName %SERIAL:6%-%LOCALUSERNAME:8%
  ```

### Optional Parameters

#### `--clientId`
Specifies the encrypted credentials for Jamf API authentication.

- **Type**: string
- **Example**:
  ```bash
  --clientId "myclientId" OR --clientId "ENC:myencryptedclientid"
  ```

#### `--clientSecret`
Specifies the encrypted credentials for Jamf API authentication.

- **Type**: string
- **Example**:
  ```bash
  --clientSecret "myclientSecret" OR --clientSecret "ENC:myencryptedclientsecret"
  ```

#### `--case`
Specifies how the computer name is formatted:

- `upper`: Converts the name to uppercase.
- `lower`: Converts the name to lowercase.
- `title`: Capitalizes the first letter of each token.

- **Type**: string
- **Choices**: `upper`, `lower`, `title`
- **Default**: None
- **Example**:
  ```bash
  rocketman RenameComputer --case title
  ```

#### `--managedSubstitution [json]`
Supplies your own substitution rules as a JSON object, for naming schemes that need values RCC does not collect on its own.

- **Type**: string (JSON)
- **Example**:
  ```bash
  --managedSubstitution '{"SITECODE":["NYC"]}'
  ```

### Values pulled from the Jamf computer record

These tokens are filled in from the Mac's record in Jamf Pro. Using any of them requires `--clientId` and `--clientSecret`; without them the tool stops with an error.

`%ASSETTAG%` · `%ASSET_TAG%` · `%SITE%` · `%USERNAME%` · `%FULLNAME%` · `%EMAIL%` · `%PHONE%` · `%POSITION%` · `%DEPARTMENT%` · `%BUILDING%`

Extension Attributes are available by ID, as `%EA_<id>%` — for example `%EA_39%`.

### Naming Scheme Tokens

Tokens enclosed in `%` that are replaced with corresponding values can be formatted to extract substrings:

- **`:n`**: Uses the first `n` characters.
- **`:-n`**: Uses the last `n` characters.
- **`:=n`**: Uses the center `n` characters.
If a token has no value, it is replaced with an empty string and the run continues. Build your scheme so that a missing value still yields a usable name — the run only fails if the finished name is empty.

#### Flexible Token Substitution for Managed Variables

Tokens are written between percent signs. Anything that is not a recognised token is kept as literal text.

For example, using:
```xml
<key>computerName</key>
<string>%BUILDING:3%-%USERNAME:5%</string>
<key>clientId</key>
<string>...</string>
<key>clientSecret</key>
<string>ENC:...</string>
```
will extract the first 3 characters of the `BUILDING` value and the first 5 characters of the `USERNAME` value. A token with no value resolves to an empty string, so plan your scheme so that a missing value still produces a usable name.

#### Local Computer Variables

These tokens are available on every system:

- **`%SERIAL%`**: Device serial number.
- **`%MAC%`**: MAC address of the primary network interface.
- **`%UDID%`**: Unique Device Identifier.
- **`%LOCALUSERNAME%`**: Currently logged-in user’s short username.
- **`%LOCALFULLNAME%`**: Currently logged-in user’s full name.
- **`%MODEL%`**: Model identifier.
- **`%ARCH%`**: Architecture type.

## Redefining Token Values

Use `--managedSubstitution` to supply your own values as a JSON object, for anything RCC does not collect itself:

```bash
--managedSubstitution '{"SITECODE":["NYC"],"REGION":["EMEA"]}'
```

Those keys then become tokens in the naming scheme, for example `%SITECODE%`.

## Advanced Usage Example

The following example renames the computer using complex formatting and substitution:

```bash
rocketman RenameComputer \
  --computerName %MODEL:3%-%BUILDINGNAME:3%-%SERIAL:-4%-%ASSET_TAG%-%SITE% \
  --case lower \
  --clientId ... \
  --clientSecret ...
```

## Important Notes

1. **Jamf Integration**: After computing the name, the tool runs:
   ```bash
   jamf setComputerName -name $COMPUTERNAME
   ```
3. **Substitution Scope**: Substitution applies only to recognised tokens (e.g. `%SERIAL%`). Anything else is kept as literal text.

## Inspiration

The token substitution method used in this tool is inspired by the approach taken in [Setup Manager](https://github.com/jamf/Setup-Manager). More info about their implementation is available in the [ConfigurationProfile.md](https://github.com/jamf/Setup-Manager/blob/main/ConfigurationProfile.md#substitution) document.

## JSON Scheme

```json
{
  "title": "Rename Computer (tech.rocketman.rename)",
  "type": "object",
  "properties": {
    "computerName": {
      "title": "Computer Name Scheme",
      "description": "The naming scheme. Tokens are written between percent signs, e.g. %SERIAL:6%-%LOCALUSERNAME:8%. Substring modifiers :6 (first n), :-4 (last n) and :=3 (centre n) are supported.",
      "property_order": 1,
      "type": "string",
      "default": "%SERIAL:6%-%LOCALUSERNAME:8%"
    },
    "case": {
      "title": "Case",
      "description": "Optional case transformation for the final name.",
      "property_order": 2,
      "type": "string",
      "options": {
        "enum_titles": [
          "UPPER — Converts the name to uppercase",
          "LOWER — Converts the name to lowercase",
          "TITLE — Capitalizes the first letter of each token"
        ]
      },
      "enum": [
        "upper",
        "lower",
        "title"
      ]
    },
    "clientId": {
      "title": "Client ID",
      "description": "Specifies the Client ID for Jamf API authentication.  Required when the naming scheme uses any value from the Jamf computer record. It is recommended to Encrypt these credentials using RCC's Encrypt tool.",
      "property_order": 4,
      "type": "string"
    },
    "clientSecret": {
      "title": "Client Secret",
      "description": "Specifies the Client Secret for Jamf API authentication.  Required when the naming scheme uses any value from the Jamf computer record. It is recommended to Encrypt these credentials using RCC's Encrypt tool.",
      "property_order": 5,
      "type": "string"
    }
  },
  "required": [
    "computerName"
  ]
}
```
