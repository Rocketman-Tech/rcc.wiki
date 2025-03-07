The **List All FileVault Enabled Users** tool identifies and displays all user accounts on a macOS device that have FileVault enabled. Designed primarily for use within a Jamf extension attribute, this tool simplifies automated reporting and compliance monitoring.

## Recommended Usage: Jamf Extension Attribute

To integrate this tool into a Jamf extension attribute, use the following script example:

### Jamf Extension Attribute Script

```bash
#!/bin/zsh

# Run the Rocketman tool
result=$(rocketman ListAllFileVaultEnabledUsers 2>&1)

# Check for errors or empty output
if [[ $? -ne 0 || -z "$result" ]]; then
    result="Rocketman tool failed or returned no output"
else
    # Extract text following the last ']'
    result="${result##*\]}"
fi

echo "<result>$result</result>"
```

This script:
1. Executes the tool to retrieve a list of FileVault-enabled users.
2. Handles potential errors or empty output to ensure robust reporting in Jamf Pro.
3. Returns the result in a format suitable for Jamf Pro inventory data.

## Quick Start

This tool can also be executed directly from the command line without any parameters:

### Example Command

```bash
rocketman ListAllFileVaultEnabledUsers
```

## Command Options

### Required Parameters

None. This tool operates without requiring additional parameters or arguments.

### Optional Parameters

None. This tool operates without additional optional parameters or arguments.

## Practical Use Case

This tool is ideal for:
- **Compliance Monitoring**: Ensuring all managed devices adhere to FileVault encryption policies.
- **Security Audits**: Identifying users with active encryption privileges to verify compliance during security reviews.

### Example Scenario
In an environment that requires full-disk encryption for compliance, this tool can be integrated into Jamf Pro as an extension attribute. The resulting data can be used to create dynamic groups of non-compliant users, streamlining remediation efforts.

## Important Notes

1. **Jamf Integration Recommended**: While usable from the CLI, the tool is optimized for use within Jamf Pro extension attributes for reporting and automation.

## Screenshot Example

<img width="568" alt="Screenshot of FileVault Users" src="https://github.com/user-attachments/assets/34ea87ba-6a9d-42bf-9300-52c4a0f75825">
