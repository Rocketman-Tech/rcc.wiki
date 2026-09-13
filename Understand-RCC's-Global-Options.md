Rocketman Command Center (RCC) is a versatile CLI tool that provides multiple functionalities through various sub-tools. These tools can be invoked using a specific structure:

```
rocketman <tool-name> [global-options] [tool-specific-options]
```

Here’s how it works:

1. **Global Options**: These apply to the RCC program as a whole.
2. **Tool Selection**: Specify the tool you want to use (e.g., `TemporaryAdmin`, `UserPrivilegeManagement`).
3. **Tool-Specific Options**: Arguments or parameters that apply only to the selected tool. For detailed information on each tool’s specific options, refer to its documentation in the sidebar.

For example, to run the `ListAllFileVaultEnabledUsers` tool with the DEBUG-level logging option:

```
rocketman ListAllFileVaultEnabledUsers --log debug
```

## General Options

`--version`

Displays the version of the Rocketman Command Center.
- Default: false
- Type: boolean
- Example:
    ```
    rocketman --version
    ```

`--update`

Checks for a newer release of RCC and installs it. See [Keeping RCC Up to Date](#keeping-rcc-up-to-date) below.
- Type: boolean
- Example:
    ```
    rocketman --update
    ```

`--log`

Sets the console logging level for the program. Available levels are `DEBUG`, `INFO`, `WARNING`, `ERROR`.
- Default: `INFO`
- Type: string
- Example:
    ```
    rocketman <tool-name> --log INFO
    ```

## Configuration and Prioritization

`--plist`

Specifies the path to a `.plist` file for populating arguments.
- Default: `/Library/Managed Preferences/{domain}.plist`
- Type: string
- Example:
    ```
    rocketman <tool-name> --plist /path/to/config.plist
    ```

`-p, --priorities`

Defines the priority order of argument sources to determine which source overrides another when the same argument is defined in multiple sources. By default, the order is `local`, `plist`, `argv`: `local` is overwritten by `plist`, which is overwritten by `argv`.
- Default: ['local', 'plist', 'argv']
- Type: array
- Example:
    ```
    rocketman <tool-name> --priorities argv local plist
    ```

## Keeping RCC Up to Date

**RCC only updates when you ask it to.** Running a tool never changes the
version installed on the Mac, so a policy that grants admin rights or uploads
logs does exactly that and nothing else.

To update, run RCC with `--update` and nothing else:

```
rocketman --update
```

It checks for a newer release, installs it if there is one, and reports the
result. If the check or the install fails it says so and exits with a non-zero
status, so a Jamf policy shows a failure rather than quietly reporting success
while the Mac stays on the old version.

### Upgrading from an earlier version

`--update` is available from RCC 2.23.0. Macs running an older version cannot update themselves this way. Move them once by deploying the new package with a Jamf Pro policy, the same way RCC was first installed — see [How to Configure Jamf Pro for RCC](./How-to-Configure-Jamf-Pro-for-RCC). From then on, use `rocketman --update`.

### Recommended setup

Create a Jamf Pro policy that runs `rocketman --update` and nothing else, then
scope it the way you would scope any other change:

- Start with a small test group and confirm the new version behaves the way you
  expect in your environment.
- Widen the scope once you are satisfied.
- Set the execution frequency to suit you — ongoing on a schedule, or manual
  when you want to control the timing yourself.

Because the trigger is yours, an update reaches exactly the Macs you scoped it
to, when you chose, and never arrives unannounced in the middle of something
else.

## Note on Options Formatting

Options can be entered in several formats depending on their requirements:
- Options expecting a ***single*** value may be entered in any of the following formats:
  - `--key value`
  - `--key "value with spaces"`
- Options expecting ***multiple*** values (sometimes referred to as an `array`). The following formats are considered equal:
  - `--key value01 value02 value03`
  - `--key "value 01" "value 02" "value 03"`

Ensure that all paths and options with spaces are enclosed in quotation marks.

## Default Behavior
- `DEBUG` level logging can always be found at `/var/log/tech.rocketman.rcc.log`
- RCC installs itself and creates a global `rocketman` command alias, allowing you to invoke it from any location within Terminal.