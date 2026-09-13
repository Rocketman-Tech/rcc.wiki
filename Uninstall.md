Removes RCC from a Mac.

## What is removed

- the `rocketman` binary and its resource bundle
- RCC's LaunchDaemons and LaunchAgents (`tech.rocketman.*`)
- RCC's preference files (`/Library/Preferences/tech.rocketman.*`)
- RCC's logs, including `/var/log/tech.rocketman.rcc.log`
- the installer receipt

## What is not removed

- user accounts RCC created or changed (for example a break glass account)
- keychain items
- local group membership (for example admin rights granted by a tool)
- configuration profiles and managed preferences — unscope those in Jamf Pro

## Command

```bash
rocketman Uninstall
```

Preview what would be removed, without changing anything:

```bash
rocketman Uninstall --simulate
```

The run exits with a non-zero status if any removal fails.

> [!TIP]
> Removing RCC from a fleet: unscope RCC's configuration profiles and policies in Jamf Pro first, then run `rocketman Uninstall` from a policy.
