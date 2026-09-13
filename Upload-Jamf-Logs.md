The **Upload Jamf Logs** tool supports **multiple upload destinations** for specified files, such as log files. You can upload these files to:

- **Amazon Web Services (AWS S3)** (default, if `--uploadDestination` is omitted)
- **Google Cloud Storage (GCS)**
- **Microsoft SharePoint**
- **Cloudflare R2**

The tool handles multiple files or directories by automatically compressing them into a single zip file before upload if needed. It also enforces file size limits to prevent oversized uploads.

---

## Quick Start

### Uploading to AWS S3

If you omit `--uploadDestination`, the default behavior is to upload to AWS S3. 

Use your **AWS Access Key** and **AWS Secret Key** in place of `clientId` and `clientSecret` and bucket name in place of `bucketName` and aws region in place of `region` inside credentials plist file inside parameter `--credentialsPlistPath`.

<!-- 1. [Create an AWS account](https://aws.amazon.com).
2. Under [IAM](https://us-east-1.console.aws.amazon.com/iam/home), create a new user.  
   - Assign **AmazonS3FullAccess** permissions.
3. Generate an **Access Key** and **Secret Key** for this user. These map to `clientId` and `clientSecret`, respectively.
4. [Create a new S3 bucket](https://us-east-1.console.aws.amazon.com/s3/home). -->

**Example Command (AWS S3)**

```bash
rocketman UploadJamfLogs \
  --credentialsPlistPath "/path/to/my/credentials-s3.plist" \
  --filePaths /var/log/jamf.log /var/log/rocketman.log \
  --uploadName "logs" \
  --maxFileSize 1024 \
  --jamfLogGrabber
```

**Credentials plist file** passed to `--credentialsPlistPath`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>clientId</key>
	<string>your_aws_access_key</string>
	<key>clientSecret</key>
	<string>your_aws_secret_key</string>
	<key>region</key>
	<string>us-east-1</string>
	<key>bucketName</key>
	<string>my-bucket-name</string>
</dict>
</plist>
```

### Uploading to Google Cloud Storage (GCS)

To upload logs to a GCS bucket, set `--uploadDestination gcs` and use a **Service Account** JSON file to create your PLIST file with this arguments: `clientEmail`, `privateKey` and `bucketName` and insert this plist file path into `--credentialsPlistPath`.

<!-- Below is a quick outline:

1. [Create a Google Cloud account](https://cloud.google.com).
2. [Create a new project](https://console.cloud.google.com/projectcreate) and enable **Billing**.
3. Go to **IAM & Admin** → [**Service Accounts**](https://console.cloud.google.com/iam-admin/serviceaccounts).  
   - Create a Service Account (SA).  
   - Assign the **Storage Admin** role to the SA.  
4. Under the **Keys** tab for the SA, create a JSON key. Save it in a `.json` file.
5. [Create a Storage Bucket](https://console.cloud.google.com/storage/browser).
6. Create your PLIST file with this arguments: `clientEmail`, `privateKey` and `bucketName` and insert this plist file path into `--credentialsPlistPath`. -->

**Example Command (GCS)**

```bash
rocketman UploadJamfLogs \
  --uploadDestination gcs \
  --credentialsPlistPath "/path/to/my/credentials-gcs.plist" \
  --filePaths /var/log/jamf.log /var/log/rocketman.log \
  --uploadName "logs" \
  --jamfLogGrabber
```

**Credentials plist file** passed to `--credentialsPlistPath`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>clientEmail</key>
	<string>your-service-account-client-email</string>
	<key>privateKey</key>
	<string>your-service-account-private-key</string>
	<key>bucketName</key>
	<string>my-bucket-name</string>
</dict>
</plist>
```

### Uploading to SharePoint

To upload logs to SharePoint, set `--uploadDestination sharepoint` and specify the specific arguments into the plist file defined at `--credentialsPlistPath`

<!-- 1. Create a **Microsoft SharePoint** account.
2. Create the appropriate **SharePoint site**.
3. Create an **App** for the site and generate credentials (client ID & client secret).
4. Grant permissions for the app to upload files.
5. Run the command with the site URL, library name, and credentials. -->

**Example Command (SharePoint)**

```bash
rocketman UploadJamfLogs \
  --uploadDestination sharepoint \
  --credentialsPlistPath "/path/to/my/credentials-sharepoint.plist" \
  --filePaths /var/log/jamf.log /var/log/rocketman.log \
  --uploadName "logs" \
  --jamfLogGrabber
```

**Credentials plist file** passed to `--credentialsPlistPath`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>clientId</key>
	<string>your_client_id</string>
	<key>clientSecret</key>
	<string>your_client_secret</string>
	<key>bucketName</key>
	<string>Documents</string>
        <key>sharepointSiteUrl</key>
        <string>https://<domain>/sites/<site></string>
</dict>
</plist>
```

---

## Command Options

Below are the common parameters. Some may only apply to certain upload destinations.

### Required Parameters (Depending on Destination)

#### `--uploadDestination [string]`
Specifies the target location for uploads. Valid options:

- `gcs` (Google Cloud Storage)
- `s3` (AWS S3) - _default if omitted_
- `sharepoint` (Microsoft SharePoint)
- `r2` (Cloudflare R2)

> A destination name that is not in this list is not treated as an error: nothing is uploaded and the command still finishes successfully. Check the spelling if a run appears to do nothing.

**Example**:
```bash
rocketman UploadJamfLogs --uploadDestination s3
```

#### `--credentialsPlistPath [string]`
Path to the plist file holding the credentials for the chosen destination. Required for `gcs`, `s3` and `sharepoint`. For `r2` it is optional — you can pass the credentials directly on the command line instead (see below).

* gcs (clientEmail, privateKey, bucketName)
* s3  (clientId, clientSecret, bucketName, region)
* sharepoint (clientId, clientSecret, bucketName, sharepointSiteUrl)
* r2  (accessKeyId, secretAccessKey, accountId, bucketName)

Any credential value in the plist may be stored as an encrypted string produced by the [Encrypt](./Encrypt) tool, instead of in clear text.

**Example**:
```bash
rocketman UploadJamfLogs --credentialsPlistPath "/path/to/my/credentials.plist"
```

#### `--accessKeyId`, `--secretAccessKey`, `--accountId`, `--bucketName` (Cloudflare R2 only)
The R2 credentials, passed directly rather than through a plist. **All four must be supplied together.** When they are, they are used and `--credentialsPlistPath` is not needed; if any is missing, the tool falls back to the plist.

Encrypt the secret with the [Encrypt](./Encrypt) tool.

**Example**:
```bash
rocketman UploadJamfLogs \
  --uploadDestination r2 \
  --accessKeyId "..." \
  --secretAccessKey "ENC:..." \
  --accountId "..." \
  --bucketName "my-bucket"
```

#### `--uploadName [string]`
Name for the zip file that gets created and uploaded, containing everything listed in `--filePaths`. Give it a name **without** an extension — `.zip` is appended for you.

- **Type**: string
- **Default**: `upload-files`
- **Example**:
  ```bash
  rocketman UploadJamfLogs --uploadName "log_backup"
  ```

> Uploads to Cloudflare R2 ignore this name. R2 objects are stored as `<device serial number>/<timestamp>.zip`, so uploads from a fleet sort themselves by device.

### Optional Parameters

#### `--filePaths [list of paths]`
A list of file or directory paths to be uploaded. If multiple files or directories are specified, they are first compressed into a single zip file named according to `--uploadName`.

- **Type**: list of strings
- **Default**: `/var/log/jamf.log` if no other path is specified
- **Example**:
  ```bash
  rocketman UploadJamfLogs --filePaths /var/log/jamf.log /var/log/install.log
  ```

#### `--maxFileSize [integer]`
Defines the maximum allowable file size for the upload in megabytes (MB). If the generated zip file exceeds this size, the upload will be aborted with an error message.

- **Type**: integer
- **Default**: 1024 (1 GB)
- **Example**:
  ```bash
  rocketman UploadJamfLogs --maxFileSize 1024
  ```

#### `--domain [string]`
Specifies the domain for local or managed preference settings in plist files. Useful for configuring persistent options.

- **Type**: string
- **Default**: `tech.rocketman.uploadJamfLogs`
- **Example**:
  ```bash
  rocketman UploadJamfLogs --domain "tech.rocketman.uploadJamfLogs"
  ```

#### `--jamfLogGrabber`

> Also collects a **sysdiagnose** and protected diagnostics. That takes several minutes and produces a large bundle — size your `--maxFileSize` accordingly.

Execute jamf log grabber script to automatic get all jamf important file to zip.

- **Type**: flag
- **Example**:
  ```bash
  rocketman UploadJamfLogs --jamfLogGrabber
  ```

## JSON Scheme

```json
{
  "title": "Upload Jamf Logs (tech.rocketman.uploadJamfLogs)",
  "description": "Commands to upload logs to jamf.",
  "properties": {
    "credentialsPlistPath": {
      "title": "Credentials Plist Path",
      "description": "Path to the plist file with specific data and credentials for each type of upload destination",
      "property_order": 1,
      "type": "string"
    },
    "uploadName": {
      "title": "Upload Name",
      "description": "Name of the zip file that will contain the files uploaded from --filePaths and stored in jamf",
      "property_order": 2,
      "type": "string"
    },
    "filePaths": {
      "title": "File Paths",
      "description": "Logs file paths to send to jamf.",
      "property_order": 3,
      "type": "array",
      "items": {
        "type": "string",
        "title": "Path"
      }
    },
    "maxFileSize": {
      "title": "Max File Size",
      "description": "Defines the maximum allowable file size for the upload in megabytes (MB)",
      "property_order": 4,
      "type": "integer"
    }
  }
}
```