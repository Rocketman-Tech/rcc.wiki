The **Get Backdoor Admin Password From Keychain** tool retrieves the password of a designated "backdoor" or breakglass admin account from the system keychain. It is primarily designed for integration with Jamf extension attributes.

## Recommended Usage: Jamf Extension Attribute

To use this tool effectively within a Jamf extension attribute, refer to the following script example:

### Jamf Extension Attribute Script

```bash
#!/bin/zsh

# Define the username, extension attribute and key chain path of the backdoor admin account
BreakglassAdminUsername=$(defaults read "/Library/Managed Preferences/tech.rocketman.breakglass.plist" shortName)
BreakglassAdminExtAttr=$(defaults read "/Library/Managed Preferences/tech.rocketman.breakglass.plist" extAttr)
BreakglassAdminKeyChain=$(defaults read "/Library/Managed Preferences/tech.rocketman.breakglass.plist" keyChain)

# Check if rocketman (RCC) is installed
if ! command -v rocketman &>/dev/null; then
    echo "<result>RCC Not Installed</result>"
    exit 0
fi

# Retrieve the password from the keychain
BreakglassAdminLog=$(
    rocketman GetBackdoorAdminPasswordFromKeychain \
    --shortName "$BreakglassAdminUsername" \
    --extAttr "$BreakglassAdminExtAttr" \
    --keyChain "$BreakglassAdminKeyChain" \
    2>/dev/null
)
exitCode=$?

BreakglassAdminPassword=$(echo "$BreakglassAdminLog" | tail -n2 | head -n1)

# Evaluate the result
if [[ $exitCode -eq 0 && -n "$BreakglassAdminPassword" ]]; then
    echo "<result>$BreakglassAdminPassword</result>"
elif [[ $exitCode -eq 1 ]]; then
    # Tool indicates no password set
    echo "<result>No Backdoor Admin Password Set</result>"
else
    # Any other non-zero exit code is considered an unknown error
    echo "<result>Other Error Occurred</result>"
fi

```

This script:
1. Sets the username, extension attribute and keychain path for a backdoor admin account.
2. Checks if the Rocketman Command Center (RCC) is installed and indicates if it is not.
3. Attempts to securely retrieve the password for the specified account from the keychain using RCC.
4. Outputs the password or a relevant status message in a format suitable for Jamf extension attributes.

## Command Options

### Required Parameters

None. This tool can run without specifying optional parameters.

---

### Optional Parameters

#### `--shortName [string]`
The short name or username of the admin account whose password is stored in the keychain.

- **Type**: string  
- **Default**: `commander`  
- **Example**:
  ```bash
  rocketman GetBackdoorAdminPasswordFromKeychain --shortName breakglass
  ```

---

#### `--extAttr [string]`
The name of the extension attribute used to store the password in the keychain. This attribute enables precise retrieval of the password.

- **Type**: string  
- **Default**: `RCC Break Glass Admin Password`  
- **Example**:
  ```bash
  rocketman GetBackdoorAdminPasswordFromKeychain --extAttr "BreakGlass Admin Password"
  ```

---

#### `--domain [string]`
Specifies the domain to use for locating configuration options in local or managed `.plist` files.

- **Type**: string  
- **Default**: `tech.rocketman.getbdadminpassfromkeychain`  
- **Example**:
  ```bash
  rocketman GetBackdoorAdminPasswordFromKeychain --domain "custom.domain.getBackdoorPassword"
  ```

---

#### `--keyChain [string]`
Path to the keychain file where the password is stored. Typically set to `/Library/Keychains/System.keychain` for system-wide credentials.

- **Type**: string  
- **Default**: `/Library/Keychains/System.keychain`  
- **Example**:
  ```bash
  rocketman GetBackdoorAdminPasswordFromKeychain --keyChain /Library/Keychains/System.keychain
  ```

## Important Notes

- **Recommended Usage**: While this tool can be used directly from the command line, its primary use case is within Jamf extension attributes for secure, automated password retrieval.
- **Keychain Access**: Ensure the specified keychain file contains the correct password entry. Use the `--keyChain` parameter to point to the appropriate file.
- **Case Sensitivity**: The extension attribute provided with `--extAttr` is case-sensitive. Ensure it matches the exact name used in the keychain.

## Screenshot Example

<img width="546" alt="image" src="https://github.com/user-attachments/assets/03bae968-3749-4dc5-a863-72164d4fb9b9">

## Output

The password is written to **standard output** on its own; everything else — progress, warnings, errors — goes to standard error. That separation is what lets an Extension Attribute capture the value cleanly.

If no password is stored, the tool exits with a non-zero status and explains why on standard error, so the Extension Attribute can report "no password set" rather than an empty value.

## JSON Scheme

```json
{
  "title": "Get Backdoor Admin Password From Keychain (tech.rocketman.getbdadminpassfromkeychain)",
  "description": "Retrieves the break glass admin password from the System keychain, for use in a Jamf Pro Extension Attribute.",
  "properties": {
    "shortName": {
      "title": "Short Name",
      "description": "Short name of the break glass account whose password is retrieved. Must match the account created by Break Glass Admin.",
      "type": "string",
      "default": "commander",
      "property_order": 1
    },
    "extAttr": {
      "title": "Keychain Service Name",
      "description": "Name of the keychain entry holding the password. Case-sensitive, and must match what Break Glass Admin used.",
      "type": "string",
      "default": "RCC Break Glass Admin Password",
      "property_order": 2
    },
    "keyChain": {
      "title": "Keychain Path",
      "description": "Keychain the password is read from.",
      "type": "string",
      "default": "/Library/Keychains/System.keychain",
      "property_order": 3
    }
  }
}
```
