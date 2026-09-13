The **Self Service Email** tool generates a pre-filled email template that users can send via their email client. It automatically composes the email with specified recipients, subject, and body content. If an email client is not set up, the tool provides a fallback by saving the email as a plain text file for manual use.

## Quick Start

To quickly compose and open an email, run the following command:

### Example Command

```bash
rocketman SelfServiceEmail \
  --clientId ... \
  --clientSecret ENC:... \
  --to "helpdesk@example.com" \
  --subject "Assistance Request" \
  --body "Please provide details about your issue."
```

This example creates an email addressed to `helpdesk@example.com` with the subject "Assistance Request" and the specified body content. The email will open in the user’s default email client.

## Command Options

### Required Parameters

#### `--clientId [string]`
Specifies the encrypted credentials for Jamf API authentication.

- **Type**: string
- **Example**:
  ```bash
  --clientId "..." OR --clientId "ENC:..."
  ```

#### `--clientSecret [string]`
Specifies the encrypted credentials for Jamf API authentication.

- **Type**: string
- **Example**:
  ```bash
  --clientSecret "..." OR --clientSecret "ENC:..."
  ```

#### `--to [string]`
Specifies the recipient's email address.

- **Type**: string
- **Example**:
  ```bash
  --to "helpdesk@example.com"
  ```

#### `--subject [string]`
Sets the subject of the email.

- **Type**: string
- **Example**:
  ```bash
  --subject "Assistance Request"
  ```

#### `--body [string]`
Defines the main content of the email.

- **Type**: string
- **Example**:
  ```bash
  --body "Please provide details about your issue."
  ```

### Optional Parameters

#### `--cc [string]`
Specifies additional recipients to be copied on the email. Separate multiple addresses with commas.

- **Type**: string
- **Default**: None
- **Example**:
  ```bash
  --cc "teamlead@example.com,manager@example.com"
  ```

#### `--bcc [string]`
Adds blind carbon copy recipients, whose addresses are hidden from other recipients. Separate multiple addresses with commas.

- **Type**: string
- **Default**: None
- **Example**:
  ```bash
  --bcc "admin@example.com"
  ```

#### `--domain [string]`
Specifies the domain for settings in local or managed plists.

- **Type**: string
- **Default**: `tech.rocketman.selfservicemail`
- **Example**:
  ```bash
  --domain "custom.domain.selfservicemail"
  ```

## Advanced Usage Example

The following command creates an email with multiple recipients and additional information retrieved from Jamf API:

```bash
rocketman SelfServiceEmail \
  --to "helpdesk@example.com" \
  --cc "supervisor@example.com" \
  --bcc "admin@example.com" \
  --subject "Technical Support Needed" \
  --body "Please assist with the following issue: ..." \
  --clientId "..." \
  --clientSecret "..."
```

If the default email client cannot be opened, the email is written to a text file named `EmailTemplate.txt` in the user's temporary folder and opened for them, so the details can be copied by hand.

## Important Notes

1. **Fallback when the email client cannot be opened**:
   - The message is written to `EmailTemplate.txt` in the user's temporary folder and opened for them. It contains the recipient, CC, subject and body.
   - BCC recipients are not carried into the file.
   - This only happens when opening the email client actually fails — not merely because a particular client is unusual.

2. **Jamf Pro lookup is not optional**:
   - `--clientId` and `--clientSecret` are always required, and the lookup always runs. If the Mac's record cannot be read, no email is produced at all.
   - The details appended to the body include the user's full name, computer model and Jamf Pro record ID.
   - Some deployments also append a value taken from an Extension Attribute. Where that attribute is not present, the value is simply left empty.

4. **Platform Limitations**: 
   - The tool relies on the `mailto` protocol to interact with the default email client, which may behave differently across platforms. Ensure the default email client is properly configured.

## Inspiration

Inspired by @emily's Jamf Nation Post: [Sending Emails via JSS](https://www.jamf.com/jamf-nation/discussions/12166/sending-emails-via-jss)

## JSON Scheme

```json
{
  "title": "Self Service Email (tech.rocketman.selfservicemail)",
  "description": "Opens the user's email client with a pre-filled message, enriched with details from the Mac's Jamf Pro record.",
  "properties": {
    "to": {
      "title": "To",
      "description": "Recipient address.",
      "type": "string",
      "property_order": 1
    },
    "subject": {
      "title": "Subject",
      "description": "Subject line.",
      "type": "string",
      "property_order": 2
    },
    "body": {
      "title": "Body",
      "description": "Body text. Details from the Jamf Pro record are appended to it.",
      "type": "string",
      "property_order": 3
    },
    "cc": {
      "title": "CC",
      "description": "Carbon copy recipients.",
      "type": "string",
      "property_order": 4
    },
    "bcc": {
      "title": "BCC",
      "description": "Blind carbon copy recipients. Not carried into the fallback text file.",
      "type": "string",
      "property_order": 5
    },
    "clientId": {
      "title": "Client ID",
      "description": "Client ID for Jamf API authentication. It is recommended to encrypt these credentials using RCC's Encrypt tool.",
      "type": "string",
      "property_order": 6
    },
    "clientSecret": {
      "title": "Client Secret",
      "description": "Client secret for Jamf API authentication. It is highly recommended to encrypt these credentials using RCC's Encrypt tool.",
      "type": "string",
      "property_order": 7
    }
  },
  "required": [
    "to",
    "subject",
    "body",
    "clientId",
    "clientSecret"
  ]
}
```
