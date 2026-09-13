This tool sets the macOS system time zone, the "set time zone automatically" toggle, and the NTP server. Every option is independent — only the settings you pass are touched, so you can pin a time zone without changing the NTP server, or vice versa.

The requested time zone is validated against the list macOS itself reports (`systemsetup -listtimezones`, plus `UTC`, which that list omits) **before** anything is changed. An unknown name fails without leaving the Mac half-configured.

> **Tip:** when you pin a time zone with `--timezone`, also set `--automaticTimeZone false`. Otherwise macOS reverts your setting the next time it checks the device's location.

## Command Options

`rocketman SetTimeZone`

### Optional Parameters

All three settings are optional, but passing none of them leaves nothing for the tool to do.

#### `--timezone [string]`
The time zone to apply, written exactly as macOS reports it.

- **Type**: string
- **Example**:
  ```bash
  --timezone "America/New_York"
  ```

#### `--automaticTimeZone [true|false]`
Enables or disables "Set time zone automatically using your current location".

- **Type**: boolean
- **Example**:
  ```bash
  --automaticTimeZone false
  ```

#### `--ntpServer [string]`
The network time server the Mac should use.

- **Type**: string
- **Example**:
  ```bash
  --ntpServer "time.apple.com"
  ```

#### `--domain [string]`
Specifies the domain for setting options in local or managed plists.

- **Type**: string
- **Default**: `tech.rocketman.settimezone`
- **Example**:
  ```bash
  --domain "tech.rocketman.customdomain"
  ```

## JSON Scheme

```json
{
  "title": "Set Time Zone (tech.rocketman.settimezone)",
  "description": "Sets the macOS system time zone, the automatic time zone toggle, and the NTP server. Only the settings provided are changed.",
  "properties": {
    "timezone": {
      "title": "Time Zone",
      "description": "Time zone name exactly as reported by macOS, for example America/New_York, or UTC. An unknown name fails before anything is changed.",
      "type": "string",
      "property_order": 1
    },
    "automaticTimeZone": {
      "title": "Set Time Zone Automatically",
      "description": "Enables or disables setting the time zone automatically using the device's location. Disable this when pinning a time zone, otherwise macOS reverts it on the next location check.",
      "type": "boolean",
      "property_order": 2
    },
    "ntpServer": {
      "title": "NTP Server",
      "description": "Network time server used by the Mac, for example time.apple.com.",
      "type": "string",
      "property_order": 3
    }
  }
}
```
