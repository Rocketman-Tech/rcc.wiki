The **Rename Computer** tool programmatically renames macOS computers based on a customizable naming scheme. This tool retrieves system and configuration data, applies user-defined formatting, and sets the new computer name using Jamf.

## Quick Start

This quick start guide will show you how to programmatically rename the computer with the first 6 characters of the Serial Number, followed by a dash, followed by the first 8 characters of their Local Username, all in uppercase. 

For example, a computer might be renamed to `MX59HX-CHRISSCH`.

To do this, we will need to create the following: 

- Configuration Profile
- Policy

### Example Configuration Profile
Below is a Managed PLIST that can be deployed through a Configuration Profile to the following domain: `tech.rocketman.rename`

```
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
Specifies the naming scheme for the computer. The scheme supports tokens enclosed in `%` that are replaced with values derived from local and managed sources.

- **Type**: string
- **Required**: Yes
- **Example**:
  ```bash
  rocketman RenameComputer --computerName %MODEL:3%-%BUILDINGNAME:3%-%LOCALUSERNAME%
  ```

### Optional Parameters

#### `--domain`
Defines the domain for the managed plist. The plist includes configuration and substitution data.

- **Type**: string
- **Default**: `tech.rocketman.rename`
- **Example**:
  ```bash
  rocketman RenameComputer --domain "custom.domain.name"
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

#### `--simulate`
Simulates renaming the computer without applying changes. This is useful for testing the naming scheme.

- **Type**: flag
- **Default**: False
- **Example**:
  ```bash
  rocketman RenameComputer --simulate
  ```

#### `--computerRecordFieldPaths`
Specifies one or more `alias:field` pairs used to retrieve additional data from the computer's Jamf record via the API. These values are fetched using the computer's Jamf record and become available as tokens in the naming scheme. Provide each field as either an `alias:field` combo or simply as a field path using dot notation (e.g. `general.asset_tag`).

> [!NOTE]
> If no alias is provided (i.e. no colon is present), the token defaults to the last segment of the field path (delimited by a dot) and uppercase.

> [!IMPORTANT]
> This requires API credentials to authenticate with Jamf and retrieve the specified fields.

- **Type**: List of strings
- **Example**:
  ```bash
  --computerRecordFieldPaths general.asset_tag SITE:general.site.name
  ```
  In this example, the retrieved Jamf record fields are available as `%ASSET_TAG%` and `%SITE%` respectively.

### Naming Scheme Tokens

The tool supports tokens enclosed in `%` that are replaced with corresponding data. In addition to local and managed plist tokens, tokens can also be derived from the computer’s Jamf record via the API using the new parameter (see `--computerRecordFieldPaths`). Tokens can be formatted to extract substrings:

- **`:n`**: Uses the first `n` characters.
- **`:-n`**: Uses the last `n` characters.
- **`:=n`**: Uses the center `n` characters.

If a token cannot be resolved, the tool logs an error and exits.

#### Flexible Token Substitution for Managed Variables

In addition to the predefined local tokens, the tool also supports injecting any managed configuration variable directly into the naming scheme using an extended syntax. To do this, simply prefix the token with an equals sign (`=`) within the percent delimiters. 

For example, using:
```xml
<key>computerName</key>
<string>%=BUILDINGNAME:3%-%=USERNAME:5%</string>
```
will extract the first 3 characters of the `BUILDINGNAME` and the first 5 characters of the `USERNAME` values—even if these tokens aren’t defined as local computer variables. If a variable does not exist, its literal value is used without causing an error.

#### Local Computer Variables

These tokens are available on every system:
- **`%SERIAL%`**: Device serial number.
- **`%MAC%`**: MAC address of the primary network interface.
- **`%UDID%`**: Unique Device Identifier.
- **`%LOCALUSERNAME%`**: Currently logged-in user’s short username.
- **`%LOCALFULLNAME%`**: Currently logged-in user’s full name.
- **`%MODEL%`**: Model identifier.
- **`%ARCH%`**: Architecture type.

#### Managed Plist Variables

To access these tokens, a configuration profile must be deployed. This profile must install a managed preferences plist with the domain `tech.rocketman.computerinventory`. Below is an example configuration:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>    
    <key>MANAGEMENTID</key>
    <string>$MANAGEMENTID</string>
    <key>SITENAME</key>
    <string>$SITENAME</string>
    <key>SITEID</key>
    <string>$SITEID</string>
    <key>JAMFUSERNAME</key>
    <string>$USERNAME</string>
    <key>JAMFFULLNAME</key>
    <string>$FULLNAME</string>
    <key>EMAIL</key>
    <string>$EMAIL</string>
    <key>PHONE</key>
    <string>$PHONE</string>
    <key>POSITION</key>
    <string>$POSITION</string>
    <key>DEPARTMENTNAME</key>
    <string>$DEPARTMENTNAME</string>
    <key>DEPARTMENTID</key>
    <string>$DEPARTMENTID</string>
    <key>BUILDINGNAME</key>
    <string>$BUILDINGNAME</string>
    <key>BUILDINGID</key>
    <string>$BUILDINGID</string>
    <key>ROOM</key>
    <string>$ROOM</string>
    <key>MACADDRESS</key>
    <string>$MACADDRESS</string>
    <key>JSSID</key>
    <string>$JSSID</string>
    <key>PROFILEJSSID</key>
    <string>$PROFILEJSSID</string>
  </dict>
</plist>
```

Once this configuration profile is deployed, the following tokens become available:
- **`%MANAGEMENTID%`**: Device management ID assigned by Jamf Pro
- **`%SITENAME%`**: Site Name
- **`%SITEID%`**: Site ID
- **`%USERNAME%`**: Username associated with the computer in Jamf Pro (computer-level profiles only)
- **`%FULLNAME%`** or **`%REALNAME%`**: Full Name
- **`%EMAIL%`**: Email Address
- **`%PHONE%`**: Phone Number
- **`%POSITION%`**: Position
- **`%DEPARTMENTNAME%`**: Department Name
- **`%DEPARTMENTID%`**: Department ID
- **`%BUILDINGNAME%`**: Building Name
- **`%BUILDINGID%`**: Building ID
- **`%ROOM%`**: Room
- **`%JSSID%`**: Jamf Pro ID
- **`%PROFILEJSSID%`**: Jamf Pro ID of the Configuration Profile
- **`%EXTENSIONATTRIBUTE_#%`**: Extension Attribute ID Number (replace `#` with the attribute ID).

> [!NOTE]
> **Data Sourcing Order**
> 
> The tool now populates tokens using a cascading fallback system:
> - **Local Data**: Tokens are first populated from data available on the local computer.
> - **Managed Preferences**: If a token isn’t found locally, the tool checks the managed preferences plist
> - **Jamf Inventory**: Finally, any unresolved tokens are filled using data from Jamf Inventory (including General, Location, and Hardware information).
> 
> This layered approach ensures that the most relevant data is used for naming, with graceful fallbacks if certain values are missing.

## Redefining Token Values

You can redefine token values using substitution rules stored in a managed plist named `tech.rocketman.tokensubstitution` (this filename cannot be changed).

> [!TIP]
> Wildcard matching is supported—use the asterisk (`*`) as a wildcard at the beginning or end of the string to match any characters.

> [!IMPORTANT]
> Rules are processed in order, so ensure that any default or catch-all rule is placed last.

For example, to handle variations in model names (such as `Mac mini (M2, 2023)` or `Mac mini (M1, 2020)`) you can define the following:

### Managed Substitution Example
```xml
<plist version="1.0">
  <dict>
    <key>BUILDINGNAME</key>
    <array>
      <string>Minneapolis:MSP</string>
      <string>Denver:DEN</string>
    </array>
    <key>MODEL</key>
    <array>
      <string>MacBook Pro*:MBP</string>
      <string>MacBook Air*:MBA</string>
      <string>iMac*:IMC</string>
      <string>Mac Mini*:MCM</string>
      <string>*:UNK</string>
    </array>
  </dict>
</plist>
```

This configuration replaces `Minneapolis` with `MSP` and `MacBook Pro` with `MBP` in the naming scheme.

## Advanced Usage Example

The following example renames the computer with complex formatting and substitution:

```bash
rocketman RenameComputer \
  --computerName %MODEL:3%-%BUILDINGNAME:3%-%SERIAL:-4% \
  --case lower \
  --simulate
```

This outputs a simulated name like `mbp-fln-1hw9`.

## Important Notes

1. **Jamf Integration**: After computing the name, the tool runs:
   ```bash
   jamf setComputerName -name $COMPUTERNAME
   ```
2. **Testing**: Use `--simulate` to verify the naming scheme before applying changes.
3. **Substitution Scope**: Substitution only applies to tokens with finite values, such as `BUILDINGNAME` or `MODEL`.

## Inspiration

The token substitution method used in this tool is inspired by the approach taken in [Setup Manager](https://github.com/jamf/Setup-Manager). More info about their implementation is available in the [ConfigurationProfile.md](https://github.com/jamf/Setup-Manager/blob/main/ConfigurationProfile.md#substitution) document.
