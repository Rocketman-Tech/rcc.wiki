Read a field from the database

## Command Options

### Required Parameters

#### `--table [str]`
Specifies the name of the table in the database

- **Type**: string
- **Example**:
  ```bash
  --staticGroupName "EditUserProfileModel"
  ```

#### `--key [string]`
Column I want to read from the database table

- **Type**: string
- **Example**:
  ```bash
  --key "username"
  ```

### Optional Parameters

#### `--domain [string]`
Domain for options set in local or managed plists.

- **Type**: string
- **Default**: `tech.rocketman.fetchdatabase`
- **Example**:
  ```bash
  --domain "tech.rocketman.customdomain"
  ```