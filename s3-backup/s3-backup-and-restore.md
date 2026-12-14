# Phase 4 – S3 Backup and Recovery

## Overview

This phase implements an S3-based backup and recovery solution for the primary RHEL 10 EC2 server in the AWS Mumbai region.

The objective is to protect the Apache website and business data by storing copies in Amazon S3 and verifying that these files can be restored.

S3 Versioning is also tested to demonstrate recovery from accidental file modification.

## Backup Architecture

**Source EC2 Instance:** `DR-Primary-RHEL`

**Operating System:** Red Hat Enterprise Linux 10

**AWS Region:** Asia Pacific (Mumbai) – `ap-south-1`

**S3 Bucket:** `primary-backup-dr`

### Backup Sources

| Source | Description |
|---|---|
| `/var/www/html/` | Apache website files |
| `/opt/business-data/` | Business configuration and customer data |

### S3 Backup Structure

```text
primary-backup-dr/
└── primary-backups/
    ├── website/
    │   └── index.html
    └── business-data/
        ├── business-config.txt
        └── customers.txt
```

## S3 Bucket Configuration

Created the S3 bucket `primary-backup-dr` in the Mumbai region.

The following security settings were configured:

- S3 Versioning: Enabled.
- Default encryption: SSE-S3.
- Block Public Access: Enabled.
- Object Ownership: Bucket owner enforced.

The bucket is private and is accessed through the EC2 instance's IAM role.

## IAM Configuration

The existing EC2 IAM role `DR-Primary-EC2-Role` was used.

An inline policy named `DR-Primary-S3-Backup-Policy` was attached to the role.

The policy grants the following permissions:

| Permission | Purpose |
|---|---|
| `s3:ListBucket` | List objects in the backup bucket |
| `s3:PutObject` | Upload backup files |
| `s3:GetObject` | Download files during restoration |

The permissions are restricted to the `primary-backup-dr` bucket.

No permanent AWS access keys were configured on the EC2 instance.

## AWS CLI Installation

AWS CLI Version 2 was installed on the RHEL 10 server.

Installation prerequisites:

```bash
sudo dnf install unzip curl -y
```

Downloaded the AWS CLI installer:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "/tmp/awscliv2.zip"
```

Extracted the installer:

```bash
unzip /tmp/awscliv2.zip -d /tmp
```

Installed AWS CLI:

```bash
sudo /tmp/aws/install
```

Verified the installation:

```bash
aws --version
```

Installed version:

```text
aws-cli/2.43.5
```

## IAM Authentication Verification

Verified that the EC2 instance could authenticate through its attached IAM role.

```bash
aws sts get-caller-identity
```

The command successfully returned the AWS identity associated with the assumed EC2 role.

## S3 Connectivity Verification

Verified access to the backup bucket:

```bash
aws s3 ls s3://primary-backup-dr/
```

The command completed without errors, confirming that the EC2 instance could access the bucket.

## Backup Folder Creation

Created the backup prefixes in S3:

```bash
aws s3api put-object --bucket primary-backup-dr --key primary-backups/website/
```

```bash
aws s3api put-object --bucket primary-backup-dr --key primary-backups/business-data/
```

Verified the structure:

```bash
aws s3 ls s3://primary-backup-dr/primary-backups/
```

Both prefixes appeared successfully.

## Website Backup

The Apache website was backed up using AWS CLI:

```bash
aws s3 sync /var/www/html/ s3://primary-backup-dr/primary-backups/website/
```

The `index.html` file was uploaded successfully.

Verified the uploaded object:

```bash
aws s3 ls s3://primary-backup-dr/primary-backups/website/
```

## Business Data Backup

The business data directory was backed up:

```bash
aws s3 sync /opt/business-data/ s3://primary-backup-dr/primary-backups/business-data/
```

The following files were uploaded:

- `business-config.txt`
- `customers.txt`

Verified the uploaded objects:

```bash
aws s3 ls s3://primary-backup-dr/primary-backups/business-data/
```

## Backup Restoration Testing

Restoration was tested using a temporary directory to avoid modifying the original application files.

Created a temporary website restore directory:

```bash
cd /tmp
mkdir /tmp/dr-restore-test
cd dr-restore-test
mkdir website
```

Downloaded the website backup:

```bash
aws s3 sync s3://primary-backup-dr/primary-backups/website/ /tmp/dr-restore-test/website/
```

Verified the restored file:

```bash
ls -lh /tmp/dr-restore-test/website/
```

Checked the file contents:

```bash
cat /tmp/dr-restore-test/website/index.html
```

The original website content was successfully restored.

### Business Data Restoration

Created a temporary business data directory:

```bash
mkdir -p /tmp/dr-restore-test/business-data
```

Downloaded the business data backup:

```bash
aws s3 sync s3://primary-backup-dr/primary-backups/business-data/ /tmp/dr-restore-test/business-data/
```

Verified the restored files:

```bash
ls -lh /tmp/dr-restore-test/business-data/
```

Checked their contents:

```bash
cat /tmp/dr-restore-test/business-data/customers.txt
cat /tmp/dr-restore-test/business-data/business-config.txt
```

Both files were successfully restored and verified.

## S3 Versioning Test

A versioning test was performed to demonstrate recovery from accidental file modification.

First, created a temporary copy of the restored website file:

```bash
cp /tmp/dr-restore-test/website/index.html /tmp/index-test.html
```

Added a test comment to the temporary copy:

```bash
echo "<!-- DR versioning test: modified copy -->" >> /tmp/index-test.html
```

Uploaded the modified copy using the same S3 object key:

```bash
aws s3 cp /tmp/index-test.html s3://primary-backup-dr/primary-backups/website/index.html
```

Because S3 Versioning was enabled, the previous version was retained and a new version was created.

Both versions were visible in the S3 console.

### Original Version Recovery

Downloaded the older version of `index.html` from the S3 console.

Opened the downloaded file and verified that it contained the original website content without the modification test comment.

**Result:** Original file recovery was successful.

The original website running on EC2 was not modified during this test.

## Security Considerations

- The S3 bucket remains private.
- S3 Block Public Access is enabled.
- Server access is provided through an IAM role.
- No permanent AWS access keys are stored on the EC2 instance.
- IAM permissions are limited to the required backup bucket.
- S3 default encryption is enabled.
- S3 Versioning helps preserve previous object versions.

## Phase 4 Outcome

The S3 backup and recovery implementation was successfully completed.

The following activities were verified:

- S3 bucket creation and configuration.
- IAM-based EC2 authentication.
- AWS CLI installation and configuration.
- Website backup to S3.
- Business data backup to S3.
- Website restoration.
- Business data restoration.
- S3 Versioning and original file recovery.

**Phase Status: Completed**
