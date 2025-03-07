# Upload Jamf Logs

The **Upload Jamf Logs** tool supports **multiple upload destinations** for specified files, such as log files. You can upload these files to:

- **Amazon Web Services (AWS S3)** (default, if `--uploadDestination` is omitted)
- **Google Cloud Storage (GCS)**
- **Microsoft SharePoint**

The tool handles multiple files or directories by automatically compressing them into a single zip file before upload if needed. It also enforces file size limits to prevent oversized uploads.

---

## Quick Start

### Uploading to AWS S3

If you omit `--uploadDestination`, the default behavior is to upload to AWS S3. 

Use your **AWS Access Key** and **AWS Secret Key** in place of `--clientId` and `--clientSecret`.

<!-- 1. [Create an AWS account](https://aws.amazon.com).
2. Under [IAM](https://us-east-1.console.aws.amazon.com/iam/home), create a new user.  
   - Assign **AmazonS3FullAccess** permissions.
3. Generate an **Access Key** and **Secret Key** for this user. These map to `--clientId` and `--clientSecret`, respectively.
4. [Create a new S3 bucket](https://us-east-1.console.aws.amazon.com/s3/home). -->

**Example Command (AWS S3)**

```bash
rocketman UploadJamfLogs \
  --bucketName "your-s3-bucket" \
  --awsRegion "us-east-1" \
  --clientId "your_aws_access_key" \
  --clientSecret "your_aws_secret_key" \
  --filePaths /var/log/jamf.log /var/log/rocketman.log \
  --uploadName "logs" \
  --maxFileSize 50000
```

### Uploading to Google Cloud Storage (GCS)

To upload logs to a GCS bucket, set `--uploadDestination gcs` and use a **Service Account** JSON file as your `--clientSecret`.

<!-- Below is a quick outline:

1. [Create a Google Cloud account](https://cloud.google.com).
2. [Create a new project](https://console.cloud.google.com/projectcreate) and enable **Billing**.
3. Go to **IAM & Admin** → [**Service Accounts**](https://console.cloud.google.com/iam-admin/serviceaccounts).  
   - Create a Service Account (SA).  
   - Assign the **Storage Admin** role to the SA.  
4. Under the **Keys** tab for the SA, create a JSON key. Save it in a `.json` file.
5. The path to this JSON file will be passed via `--clientSecret`.
6. [Create a Storage Bucket](https://console.cloud.google.com/storage/browser). -->

**Example Command (GCS)**

```bash
rocketman UploadJamfLogs \
  --uploadDestination gcs \
  --bucketName "your-gcs-bucket" \
  --clientSecret "/path/to/service_account_credentials.json" \
  --filePaths /var/log/jamf.log /var/log/rocketman.log \
  --uploadName "logs"
```

### Uploading to SharePoint

To upload logs to SharePoint, set `--uploadDestination sharepoint` and specify the SharePoint site URL via `--sharepointSiteUrl`. The library or document folder name is specified by `--bucketName`.

<!-- 1. Create a **Microsoft SharePoint** account.
2. Create the appropriate **SharePoint site**.
3. Create an **App** for the site and generate credentials (client ID & client secret).
4. Grant permissions for the app to upload files.
5. Run the command with the site URL, library name, and credentials. -->

**Example Command (SharePoint)**

```bash
rocketman UploadJamfLogs \
  --uploadDestination sharepoint \
  --bucketName "Documents" \
  --sharepointSiteUrl "https://<domain>/sites/<site>" \
  --clientId "your_client_id" \
  --clientSecret "your_client_secret" \
  --filePaths /var/log/jamf.log /var/log/rocketman.log \
  --uploadName "logs"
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

**Example**:
```bash
rocketman UploadJamfLogs --uploadDestination s3
```

#### `--clientId [string]`
- **For AWS S3**: AWS **Access Key**.  
- **For SharePoint**: SharePoint **App Client ID**.  
- **Not used for GCS** (use `--clientSecret` with Service Account JSON only).

**Example**:
```bash
rocketman UploadJamfLogs --clientId "AWS_ACCESS_KEY"
```

#### `--clientSecret [string]`
- **For GCS**: Path to the **Service Account JSON** file.  
- **For AWS S3**: AWS **Secret Key**.  
- **For SharePoint**: SharePoint **App Client Secret**.

**Example**:
```bash
rocketman UploadJamfLogs --clientSecret "/path/to/service_account.json"
```

#### `--uploadName [string]`
Specifies the name of the zip file that will be created and uploaded. This zip file will contain all files specified by `--filePaths`.

- **Type**: string
- **Example**:
  ```bash
  rocketman UploadJamfLogs --uploadName "log_backup.zip"
  ```

### Optional Parameters

#### `--filePaths [list of paths]`
A list of file or directory paths to be uploaded. If multiple files or directories are specified, they are first compressed into a single zip file named according to `--uploadName`.

- **Type**: list of strings
- **Default**: `/var/log/jamf.log` if no other path is specified
- **Example**:
  ```bash
  rocketman UploadJamfLogs --filePaths /var/log/jamf.log /var/log/install.log
  ```

#### `--bucketName [string]`
Specifies the bucket (GCS/AWS) or site documents library (SharePoint) where files will be uploaded.

- **For GCS**: GCS bucket name  
- **For AWS S3**: S3 bucket name  
- **For SharePoint**: Name of the SharePoint documents library/folder  

**Example**:
```bash
rocketman UploadJamfLogs --uploadDestination gcs --bucketName "my-gcs-bucket"
```

#### `--awsRegion [string]`
AWS region for S3. Only required if `--uploadDestination s3`.

- **Example**:
  ```bash
  rocketman UploadJamfLogs --uploadDestination s3 --awsRegion "us-east-1"
  ```

#### `--sharepointSiteUrl [string]`
Full URL for the SharePoint site. Only required if `--uploadDestination sharepoint`.

- **Example**:
  ```bash
  rocketman UploadJamfLogs --uploadDestination sharepoint --sharepointSiteUrl "https://<domain>/sites/<site>"
  ```

#### `--maxFileSize [integer]`
Defines the maximum allowable file size for the upload in kilobytes (KB). If the generated zip file exceeds this size, the upload will be aborted with an error message.

- **Type**: integer
- **Default**: 50000 (approximately 50 MB)
- **Example**:
  ```bash
  rocketman UploadJamfLogs --maxFileSize 50000
  ```

#### `--domain [string]`
Specifies the domain for local or managed preference settings in plist files. Useful for configuring persistent options.

- **Type**: string
- **Default**: `tech.rocketman.uploadJamfLogs`
- **Example**:
  ```bash
  rocketman UploadJamfLogs --domain "tech.rocketman.uploadJamfLogs"
  ```

#### `--simulate`
Runs the command in simulation mode, which processes files and checks parameters but does not upload any files.

- **Type**: flag
- **Example**:
  ```bash
  rocketman UploadJamfLogs --simulate
  ```