[SUPER](https://github.com/Macjutsu/super) is a widely used open-source tool for managing macOS updates. On Apple silicon it needs the password of a volume owner to authorise an update — which normally means putting that password, in clear text, into a Jamf Pro policy where anyone with read access to the policy can see it.

This tool runs SUPER for you and removes that requirement. Any argument value you prefix with `ENC:` is decrypted in memory just before SUPER receives it, so the policy stores ciphertext instead of a password.

Everything else is passed through untouched. There is no list of supported SUPER options to keep in sync here: every option SUPER accepts today, and any option it gains later, works exactly as documented by SUPER itself.

## Prerequisites

- SUPER is already installed on the Mac. By default RCC looks for it at `/usr/local/bin/super`.
- You have created the encrypted values with the [Encrypt](./Encrypt) tool.

## Usage

Produce the ciphertext once:

```bash
rocketman Encrypt --value "the-account-password"
```

Then use it in your policy, in place of the plaintext:

```bash
rocketman Super --auth-local-password=ENC:<ciphertext>
```

Any value can be encrypted this way, not just the local password — for example a Jamf client secret:

```bash
rocketman Super --auth-jamf-client=<clientID> --auth-jamf-secret=ENC:<ciphertext>
```

Both argument styles work, so `--auth-local-password ENC:<ciphertext>` (with a space) behaves the same as the `=` form.

## Output is masked

SUPER prints credential values in clear text when its verbose mode is on, and verbose mode can be switched on from a configuration profile or from a previously saved preference — not only by a flag on the command line. Since Jamf captures a policy's output into the policy log, RCC streams SUPER's output back with the decrypted values masked, so a credential cannot reach the log by that route.

## Wrapper Options

These belong to RCC and are removed before SUPER runs. They are namespaced with `--rcc-` so they can never collide with a SUPER option.

#### `--rcc-simulate`
Prints the command that would run, with credentials masked, and exits without running SUPER. Use it to check a policy before deploying it.

- **Example**:
  ```bash
  rocketman Super --rcc-simulate --auth-local-password=ENC:<ciphertext>
  ```

#### `--rcc-super-path=[path]`
Runs a SUPER binary from somewhere other than the default location.

- **Default**: `/usr/local/bin/super`
- **Example**:
  ```bash
  --rcc-super-path=/path/to/super
  ```

#### `--rcc-inline`
Runs SUPER inline instead of the default behaviour.

By default RCC invokes SUPER the same way Jamf Pro invokes a script. SUPER recognises that convention and hands the rest of the work to its own background service, which lets the Jamf policy finish instead of sitting there for the length of the whole update workflow. `--rcc-inline` keeps SUPER in the foreground, which is mainly useful when you want to watch a run to completion.

- **Example**:
  ```bash
  rocketman Super --rcc-inline --rcc-simulate --auth-local-password=ENC:<ciphertext>
  ```

## Things worth knowing

- **SUPER keeps its own copy of the credentials.** Once you hand SUPER an account password, it saves the credentials in the Mac's System keychain for its later unattended runs. Encrypting the value protects it in the Jamf policy and in the logs; it does not change what SUPER stores on the device afterwards. Treat a Mac that has been seeded this way accordingly.
- **SUPER is a separate project.** RCC does not change how SUPER behaves. For what the `--auth-*` options mean and everything else SUPER can do, see the [SUPER documentation](https://github.com/Macjutsu/super).
