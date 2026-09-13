The **Encrypt** tool turns a credential into an encrypted string, so that secrets can live in a Jamf Pro policy or a configuration profile as ciphertext instead of in clear text. Pass the value in `--value`; the encrypted string is printed to the console, or written to a file with `--output`.

The output already carries the `ENC:` prefix. Copy it exactly as produced — do not add the prefix yourself.

## Command Options

`rocketman Encrypt`

### Required Parameters

#### `--value [string]`
The string you want to encrypt.

- **Type**: string
- **Example**:
  ```bash
  rocketman Encrypt --value "mycredentialsstring"
  ```

### Optional Parameters

#### `--output [string]`
Path to write the encrypted string to. Any folders in the path that do not exist are created. When omitted, the string is printed to the console instead.

- **Type**: string
- **Example**:
  ```bash
  rocketman Encrypt --value "mycredentialsstring" --output "/to/my/folder/encrypted.txt"
  ```

## How to use encrypted strings

Any RCC option that takes a credential accepts the encrypted string in place of the plaintext. RCC decrypts it in memory when the tool runs.

```bash
rocketman ChangeStaticGroupMembership \
  --staticGroupName "Temporary Admin Privileges" \
  --clientId "ENC:OGSPNBP1EGyYATPzmgCWV77YjpqOglzutjCYrdLconWyOZsa0Lg8TwEC4PDc8aINkEJuXxP2mT1yr4yolK0n7CqnCYZJfichMfpQlExQ84Q2kIgb08grXHdDmnypXv7VlK0Mz4lWA/s3fhNU/75T2tFvdYOGKXxKsABFUYIIGEpGq65X5BuVBeXJo/H0AjfKl23zt7F9W422Hen+JHCkY4M0P/MfdJ3zSY7g3w8y0UyJsmMUy+TxZfozLT0jsKZXVGpgNrjdaWgWPKz2dNxE44w/V32GKB4Q1/BZGX5xIiDxNf6Z6jIW4iRq7ikp8Fy5QenXK6zHzIuXfIfNGw==::VUY4zR4n/dg62QZGGzVSBovJDHrKxEtFJKdbdRyzZZ89fZxPFMJbD3vEiOGhrOGLve56DOmpzjJVf1qPvG6vWE8c+EBeh4KuRfaXvtNXnOW+WH/18pT3SGfXK5M=" \
  --clientSecret "ENC:XXPNDP1EGyYATPzmgCWV77YjpqOUdeGglzutjCYrdLconWyOZsa0Lg8TwEC4PDc8aINkEJuXxP2mT1yr4yolK0n7CqnCYZJfichMfpQlExQ84Q2kIgb08grXHdDmnypXv7VlK0Mz4lWA/s3fhNU/75T2tFvdYOGKXxKsAfFUYIIGEpGq65X5BuVBeXJo/jfKl23zt7F9W422Hen+JHCkY4M0P/MfdJ3zSY7g3w8y0UyJsmMUy+TxZfozLT0jsKZXVGpgNrjdaWgWPKz2dNxE44w/V32GKB4Q1/BZGX5xIiDxNf6Z6jIW4iRq7ikp8Fy5QenXK6zHzIuXfIfNGw==::VUY4zR4n/dg62QZGGzVSBovJDHrKxEtFJKdbdRyzZZ89fZxPFMJbD3vEiOGhrOGLve56DOmpzjJVf1qPvG6vWE8c+EBeh4KuRfaXvtNXnOW+WH/18pT3SGfXK5M="
```

The same applies to the [Super](./Super) tool, which forwards decrypted values to SUPER, and to any other tool's credential options.

## CAUTION

Be careful when handling the encrypted string: any whitespace, line break, or extra character will cause decryption to fail when the tool runs.
