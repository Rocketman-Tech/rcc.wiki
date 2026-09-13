The **Break Glass Admin** tool creates or manages a backdoor administrator account with a customizable, secure password. It supports both static and randomized password generation methods and is designed for emergency access to user devices. Passwords can be stored securely in the system keychain and in Jamf Pro as an Extension Attribute.

> [!NOTE]
> If the specified backdoor admin account already exists on the system, Break Glass Admin will automatically rotate its password using the configured method. It will not delete or recreate the account unless the `--force` flag is provided *and* a password change attempt fails. This ensures a safe and non-destructive update flow by default.

## Quick Start

To quickly create a backdoor admin account with a randomized password (generated using the NATO phonetic alphabet) that is stored in the local keychain and in Jamf Pro, you will need to deploy the following: 

* Configuration Profile
* Policy
* Extension Attribute

### Example Configuration Profile

Below is a Managed PLIST that can be deployed through a Configuration Profile to the following domain: `tech.rocketman.breakglass`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>passMethod</key>
    <string>nato</string>
    <key>saveToJamf</key>
    <true />
    <key>shortName</key>
    <string>breakglass</string>
    <key>extAttr</key>
    <string>RCC Break Glass Admin Password</string>
    <key>keyChain</key>
    <string>/Library/Keychains/System.keychain</string>
    <key>fullName</key>
    <string>Break Glass Admin</string>
  </dict>
</plist>
```

### Example Extension Attribute
You will need to create an Extension Attribute to retrieve the backdoor admin password if param `--saveToJamf` is specified: 

#### Jamf Extension Attribute Script

For details on setting up the Jamf Pro Extension Attribute with local keychain storage, visit:
[Get Backdoor Admin Password From Keychain](./Get-Backdoor-Admin-Password-From-Keychain) 

### Example Policy
When setting up the **Launch a Tool Script** in Jamf Pro, use the following script parameters:

- **Parameter 4** (Global Options and Tool Name): `BreakGlassAdmin`

> [!IMPORTANT]
> Make sure to check the **“Update Inventory”** box in the policy's maintenance payload. Without it, extension attributes won’t refresh during recurring check-in.

> [!TIP]
> Best practice: Run the Break Glass Admin tool on a **weekly schedule** via a recurring check-in policy to rotate the password regularly. For new devices, consider using a separate **one-time onboarding policy** to create the account and set the initial password.

## Command Options

### Primary Parameters

#### `--passMethod [nato | xkcd | names | wopr | pseudoRandom | static | custom]`
Specifies the password generation method.
- **Default:** `nato`
- **Options:**
  - `nato`: Uses words from the NATO phonetic alphabet (e.g., “WhiskeyTangoFoxtrot”).
  - `xkcd`: Generates random words in the style of the XKCD webcomic.
  - `names`: Similar to `xkcd` but uses proper names.
  - `wopr`: Mimics launch codes from the movie *WarGames* (e.g., “CPE 1704 TKS”).
  - `pseudoRandom`: Follows University of Nebraska’s LAPS format to generate a pseudorandom password.
  - `static`: Uses a user-specified password (see `--staticPassword`).
  - `custom`: Allows complete customization via additional parameters.
- **Example:**
  ```
  --passMethod xkcd
  ```

#### `--saveToJamf`
Specifies if you want to save password into jamf extension attribute.
- **Example:**
  ```
  --saveToJamf
  ```

#### `--shortName [string]`
The username for the backdoor admin account.
- **Default:** `commander`
- **Example:**
  ```bash
  --shortName emergencyAdmin
  ```

#### `--fullName [string]`
The full name associated with the backdoor admin account.
- **Default:** `Breakglass Admin`
- **Example:**
  ```bash
  --fullName "Emergency Administrator"
  ```

#### `--adminVisible`
Sets the account to be visible if this flag is enabled.
- **Type:** Boolean
- **Default:** Hidden
- **Example**:
  ```bash
  --adminVisible
  ```

#### `--staticPassword [string]`
Specifies a static password for the account.

Only applicable when using `--passMethod static`
- **Example:**
  ```bash
  --staticPassword "SuperSecretPassword123!"
  ```

#### `--num [integer]`
Defines the number of words or characters in the generated password.
- **Type**: integer
- **Default:** 12
- **Example:**
  ```bash
  --num 4
  ```

#### `--force`
Recreates the account when the password cannot be retrieved. **This deletes the existing account and its home directory**, so any data in it — and its FileVault secure token — is lost.
- **Type**: boolean
- **Example:**
  ```bash
  --force
  ```

#### `--defaultPass [string]`
A fallback password that will be attempted if the regular password retrieval process fails.
- **Example:**
  ```bash
  --defaultPass "BackupPassword123!"
  ```

#### `--keyChain [string]`
Specifies the path to the keychain file for `local` password storage.
- **Default:** `/Library/Keychains/System.keychain`
- **Example:**
  ```bash
  --keyChain "/Library/Keychains/Custom.keychain"
  ```

### Custom Method Options
Only applicable when using `--passMethod custom`
- `--minLower [integer]`: Minimum number of lowercase characters. *(Default: 1)*
- `--minUpper [integer]`: Minimum number of uppercase characters. *(Default: 1)*
- `--minDigit [integer]`: Minimum number of digits. *(Default: 1)*
- `--minSpecial [integer]`: Minimum number of special characters. *(Default: 1)*

### Advanced

#### `--clientId and --clientSecret [string]`
Specifies the credentials or encrypted credentials for Jamf API authentication.
- **Usage:** Required only if you want to search for the password by the jamf extension attribute.
- **Example:**
  ```bash
  --clientId "..." --clientSecret "..."
  ```

#### `--extAttr [string]`
Specifies the name of the Jamf Pro Extension Attribute used to store the password into keychain and jamf.
- **Default:** `RCC Break Glass Admin Password`
- **Example:**
  ```bash
  --extAttr "RCC: Breakglass Admin Password - Commander"
  ```

#### `--domain [string]`
Specifies the domain for setting options in local or managed plists.

- **Type**: string
- **Default**: `tech.rocketman.breakglass`
- **Example**:
  ```bash
  --domain "tech.rocketman.customdomain"
  ```
## Behaviour worth knowing

- **`--defaultPass` accepts more than one value.** Each is tried in turn, and each may be an encrypted string.
- **The password is always stored in the Mac's System keychain** on success. `--saveToJamf` does not write the Extension Attribute itself — it triggers an inventory update so the Extension Attribute script can read the value from the keychain.
- **The account's login keychain is deleted after a successful password change.** It cannot be carried across a password reset, and leaving it behind would lock the account out of its own saved items.
- **An unrecognised `--passMethod` falls back to `custom`** rather than being rejected.
- **`--num` is the number of words for the word-based methods, and the number of characters for `custom` and `pseudoRandom`.**
- **With `--passMethod custom`, all four minimums must be at least 1.** A zero stops the run.

## JSON Scheme

```json
{
  "title": "Break Glass Admin (tech.rocketman.breakglass)",
  "description": "Creates or manages a backdoor admin account with a randomized or static password. Supports storing the password securely in the local keychain and in Jamf Pro via an Extension Attribute.",
  "type": "object",
  "properties": {
      "passMethod": {
      "title": "Password Method",
      "description": "Defines how the password will be generated.",
      "property_order": 1,
      "type": "string",
      "options": {
        "enum_titles": [
          "NATO — Uses words from the NATO phonetic alphabet (e.g., “WhiskeyTangoFoxtrot”).",
          "XKCD — Random words in the style of the XKCD webcomic.",
          "NAMES — Like XKCD but only proper names.",
          "WOPR — Mimics launch codes from the movie WarGames (e.g., “CPE 1704 TKS”).",
          "PSEUDO RANDOM — Follows University of Nebraska’s LAPS-style format.",
          "CUSTOM — Fully customizable with minimum character class counts.",
          "STATIC — Uses the admin-provided static password."
        ]
      },
      "enum": [
        "nato",
        "xkcd",
        "names",
        "wopr",
        "pseudoRandom",
        "custom",
        "static"
      ],
      "default": "nato"
    },
    "shortName": {
      "title": "Username",
      "description": "Username for the backdoor admin account.",
      "property_order": 2,
      "type": "string",
      "default": "commander"
    },
    "fullName": {
      "title": "Full Name",
      "description": "Full name for the backdoor admin account.",
      "property_order": 3,
      "type": "string",
      "default": "Breakglass Admin"
    },
    "adminVisible": {
      "title": "Admin Visible",
      "description": "If enabled, the account is visible. By default, the account is hidden.",
      "property_order": 4,
      "type": "boolean",
      "default": false
    },
    "defaultPass": {
      "title": "Default/Fallback Password",
      "description": "Fallback password attempted if regular password retrieval fails.",
      "property_order": 5,
      "type": "string"
    },
    "num": {
      "title": "Number of Words or Characters",
      "description": "Number of randomized words or characters to use with the selected Password Method. If NATO, XKCD, NAMES, or WOPR is selected, it will be the number of words. If PSEUDO RANDOM or CUSTOM is selected, it will defined number of characters.",
      "property_order": 6,
      "type": "integer",
      "minimum": 1,
      "default": 12
    },
    "force": {
      "title": "Delete and Rebuild Account (if necessary)",
      "description": "If true, when changing the password, if the RCC stored password fails, it will delete and recreate the backdoor admin account. Warning: This will delete any files in the backdoor admin account's home folder, and will wipe out any secure tokens that exist.",
      "property_order": 7,
      "type": "boolean",
      "default": false
    },
    "staticPassword": {
      "title": "Static Password",
      "description": "Defines a static password for the backdoor admin account. Only applicable when the Static Password Method is used.",
      "property_order": 8,
      "type": "string"
    },
    "minLower": {
      "title": "Minimum Lowercase Characters",
      "description": "Minimum number of required lowercase characters to be used in randomized password. Only applicable when the Custom Password Method is used.",
      "property_order": 9,
      "type": "integer",
      "minimum": 1,
      "default": 1
    },
    "minUpper": {
      "title": "Minimum Uppercase Characters",
      "description": "Minimum number of required uppercase characters to be used in randomized password. Only applicable when the Custom Password Method is used.",
      "property_order": 10,
      "type": "integer",
      "minimum": 1,
      "default": 1
    },
    "minDigit": {
      "title": "Minimum Numbers",
      "description": "Minimum number of required digits to be used in randomized password. Only applicable when the Custom Password Method is used.",
      "property_order": 11,
      "type": "integer",
      "minimum": 1,
      "default": 1
    },
    "minSpecial": {
      "title": "Minimum Special Characters",
      "description": "Minimum number of required special characters to be used in randomized password. Only applicable when the Custom Password Method is used.",
      "property_order": 12,
      "type": "integer",
      "minimum": 1,
      "default": 1
    }
  }
}
```

## Additional Resources

When saving the backdoor admin password locally, it is saved in the **keychain** defined by the parameter (`--keyChain`) with the name defined by the parameter (`--extAttr`) for the **Account** defined by the parameter (`--shortName`). These fields must be defined in the plist `/Library/Managed Preferences/tech.rocketman.breakglass.plist` so that the `GetBackdoorAdminPasswordFromKeychain` tool can retrieve it and insert it into the `Extension Attribute` **jamf** defined in the parameter (--extAttr).

For details on setting up the Jamf Pro Extension Attribute with local keychain storage, visit:  
  [Get Backdoor Admin Password From Keychain](./Get-Backdoor-Admin-Password-From-Keychain)
