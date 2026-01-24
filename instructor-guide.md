# Instructor Guide: Lab 01 - Mapping the AI Data Lifecycle

**Module:** Introduction to AI-Powered Data Engineering  
**Lab Duration:** 60 minutes  
**Prep Time:** 15 minutes before class

---

## Overview

This lab has two components:
1. **Conceptual:** Students map the AI data lifecycle for a churn prediction use case
2. **Hands-on:** Students upload data to cloud storage using Python

The hands-on portion requires students to have cloud accounts configured. This guide walks you through helping students set up AWS, GCP, or Azure accounts and create their first storage buckets.

---

## Pre-Lab Checklist

Before the lab begins, confirm:

- [ ] Students have completed the practice problems
- [ ] Students have Python 3.10+ installed
- [ ] Students have chosen their cloud provider (AWS, GCP, or Azure)
- [ ] You have demo accounts ready for screen sharing (avoid showing personal credentials)
- [ ] The `customers.csv` dataset is accessible in the course repository

---

## Timing Breakdown

| Segment | Duration | Activity |
|---------|----------|----------|
| Cloud Setup | 15 min | Account verification, bucket creation |
| Part 1: Lifecycle Mapping | 20 min | Conceptual exercise |
| Part 2: Python Ingestion | 20 min | Coding exercise |
| Wrap-up & Validation | 5 min | Verify uploads, Q&A |

---

## Cloud Account Setup Walkthrough

Most students will need help with initial cloud setup. Walk through **one provider** live based on class majority, and direct others to the written instructions below.

> **Tip:** Ask students which provider they're using at the start. Group them if possible so they can help each other.

---

## AWS Setup Guide

### Step 1: Create an AWS Account (if needed)

1. Navigate to [https://aws.amazon.com/free](https://aws.amazon.com/free)
2. Click **"Create a Free Account"**
3. Enter email, password, and account name
4. Choose **"Personal"** account type
5. Enter payment information (required but won't be charged for free tier)
6. Complete phone verification
7. Select **"Basic Support - Free"** plan

> **Instructor Note:** AWS Free Tier includes 5GB of S3 storage for 12 months. Students should not incur charges for this lab.

### Step 2: Create an IAM User (Recommended)

Using root credentials is discouraged. Help students create an IAM user:

1. Sign in to AWS Console
2. Search for **"IAM"** in the top search bar
3. Click **"Users"** in the left sidebar
4. Click **"Create user"**
5. Enter username (e.g., `data-engineering-lab`)
6. Check **"Provide user access to the AWS Management Console"** (optional)
7. Click **"Next"**
8. Select **"Attach policies directly"**
9. Search for and select **"AmazonS3FullAccess"**
10. Click **"Next"** → **"Create user"**

### Step 3: Create Access Keys

1. Click on the newly created user
2. Go to **"Security credentials"** tab
3. Under **"Access keys"**, click **"Create access key"**
4. Select **"Command Line Interface (CLI)"**
5. Check the confirmation box and click **"Next"**
6. Click **"Create access key"**
7. **Important:** Download the CSV or copy both keys now (you won't see the secret key again)

### Step 4: Configure AWS CLI

Have students open a terminal:

```bash
# Install AWS CLI (if not already installed)
# macOS
brew install awscli

# Windows (run in PowerShell as Administrator)
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Configure credentials
aws configure
```

When prompted:
```
AWS Access Key ID: [paste access key]
AWS Secret Access Key: [paste secret key]
Default region name: us-east-1
Default output format: json
```

### Step 5: Create an S3 Bucket

```bash
# Create bucket (name must be globally unique)
aws s3 mb s3://retailpulse-raw-[student-initials]-[date]

# Example:
aws s3 mb s3://retailpulse-raw-jsmith-20250123

# Verify bucket was created
aws s3 ls
```

> **Common Issues:**
> - "Bucket name already exists" → Add random characters to make it unique
> - "Access Denied" → Check IAM permissions or credentials configuration
> - "Invalid bucket name" → Bucket names must be lowercase, 3-63 characters, no underscores

### Step 6: Verify Python SDK Access

```python
import boto3

s3 = boto3.client('s3')
response = s3.list_buckets()
print("Your buckets:")
for bucket in response['Buckets']:
    print(f"  - {bucket['Name']}")
```

---

## GCP Setup Guide

### Step 1: Create a Google Cloud Account (if needed)

1. Navigate to [https://cloud.google.com/free](https://cloud.google.com/free)
2. Click **"Get started for free"**
3. Sign in with a Google account (or create one)
4. Accept terms and continue
5. Enter payment information (required for verification; $300 free credit provided)
6. Complete the setup wizard

> **Instructor Note:** GCP provides $300 in free credits valid for 90 days. Students should not incur charges for this lab.

### Step 2: Create a Project

1. In the Google Cloud Console, click the project dropdown (top left, next to "Google Cloud")
2. Click **"New Project"**
3. Enter project name: `data-engineering-lab`
4. Note the **Project ID** (auto-generated, e.g., `data-engineering-lab-12345`)
5. Click **"Create"**
6. Wait for project creation, then select it from the dropdown

### Step 3: Enable Cloud Storage API

1. In the search bar, type **"Cloud Storage"**
2. Click **"Cloud Storage"**
3. If prompted, click **"Enable"** to enable the API

### Step 4: Create a Service Account

1. Navigate to **"IAM & Admin"** → **"Service Accounts"**
2. Click **"Create Service Account"**
3. Enter name: `lab-storage-access`
4. Click **"Create and Continue"**
5. Under "Grant this service account access to project", select role: **"Storage Admin"**
6. Click **"Continue"** → **"Done"**

### Step 5: Create and Download Service Account Key

1. Click on the service account you just created
2. Go to **"Keys"** tab
3. Click **"Add Key"** → **"Create new key"**
4. Select **"JSON"** format
5. Click **"Create"**
6. The key file will download automatically — **save it securely**

### Step 6: Configure Authentication

Have students set the environment variable pointing to their key file:

```bash
# macOS/Linux
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/your-key-file.json"

# Add to ~/.bashrc or ~/.zshrc to make permanent
echo 'export GOOGLE_APPLICATION_CREDENTIALS="/path/to/your-key-file.json"' >> ~/.bashrc

# Windows (PowerShell)
$env:GOOGLE_APPLICATION_CREDENTIALS="C:\path\to\your-key-file.json"

# Windows (permanent - run in PowerShell as Administrator)
[System.Environment]::SetEnvironmentVariable('GOOGLE_APPLICATION_CREDENTIALS', 'C:\path\to\your-key-file.json', 'User')
```

### Step 7: Install and Configure gcloud CLI (Optional but Recommended)

```bash
# macOS
brew install google-cloud-sdk

# Windows: Download installer from https://cloud.google.com/sdk/docs/install

# Linux
curl https://sdk.cloud.google.com | bash
exec -l $SHELL

# Initialize and authenticate
gcloud init
```

### Step 8: Create a Cloud Storage Bucket

**Using gcloud CLI:**
```bash
# Create bucket (name must be globally unique)
gcloud storage buckets create gs://retailpulse-raw-[student-initials]-[date] \
    --location=us-central1

# Example:
gcloud storage buckets create gs://retailpulse-raw-jsmith-20250123 --location=us-central1

# Verify bucket was created
gcloud storage buckets list
```

**Using Console (alternative):**
1. Go to Cloud Storage in the console
2. Click **"Create Bucket"**
3. Enter a unique name
4. Choose region: `us-central1`
5. Keep other defaults and click **"Create"**

### Step 9: Verify Python SDK Access

```python
from google.cloud import storage

client = storage.Client()
print("Your buckets:")
for bucket in client.list_buckets():
    print(f"  - {bucket.name}")
```

---

## Azure Setup Guide

### Step 1: Create an Azure Account (if needed)

1. Navigate to [https://azure.microsoft.com/free](https://azure.microsoft.com/free)
2. Click **"Start free"**
3. Sign in with a Microsoft account (or create one)
4. Enter phone number for verification
5. Enter payment information (required for verification; $200 free credit provided)
6. Complete identity verification

> **Instructor Note:** Azure provides $200 in free credits valid for 30 days, plus 12 months of free services. Students should not incur charges for this lab.

### Step 2: Install Azure CLI

```bash
# macOS
brew install azure-cli

# Windows (PowerShell as Administrator)
winget install -e --id Microsoft.AzureCLI

# Linux (Ubuntu/Debian)
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Verify installation
az --version
```

### Step 3: Login to Azure CLI

```bash
az login
```

This opens a browser window for authentication. After signing in, the terminal will display your subscription information.

### Step 4: Create a Resource Group

Resource groups are containers for Azure resources:

```bash
# Create resource group
az group create \
    --name data-engineering-lab-rg \
    --location eastus

# Verify creation
az group list --output table
```

### Step 5: Create a Storage Account

Storage account names must be globally unique, lowercase, 3-24 characters, numbers and letters only:

```bash
# Create storage account (name must be globally unique)
az storage account create \
    --name retailpulseraw[initials] \
    --resource-group data-engineering-lab-rg \
    --location eastus \
    --sku Standard_LRS

# Example:
az storage account create \
    --name retailpulserawjsmith \
    --resource-group data-engineering-lab-rg \
    --location eastus \
    --sku Standard_LRS

# Verify creation
az storage account list --output table
```

### Step 6: Create a Blob Container

```bash
# Get the connection string (save this!)
az storage account show-connection-string \
    --name retailpulseraw[initials] \
    --resource-group data-engineering-lab-rg \
    --output tsv

# Create container using connection string
az storage container create \
    --name raw-data \
    --account-name retailpulseraw[initials]

# Verify creation
az storage container list \
    --account-name retailpulseraw[initials] \
    --output table
```

### Step 7: Set Connection String as Environment Variable

The Azure SDK uses a connection string for authentication:

```bash
# Get connection string
CONNECTION_STRING=$(az storage account show-connection-string \
    --name retailpulseraw[initials] \
    --resource-group data-engineering-lab-rg \
    --output tsv)

# macOS/Linux - set environment variable
export AZURE_STORAGE_CONNECTION_STRING="$CONNECTION_STRING"

# Add to ~/.bashrc or ~/.zshrc to make permanent
echo "export AZURE_STORAGE_CONNECTION_STRING='$CONNECTION_STRING'" >> ~/.bashrc

# Windows (PowerShell)
$env:AZURE_STORAGE_CONNECTION_STRING="[paste connection string]"
```

### Step 8: Verify Python SDK Access

```python
import os
from azure.storage.blob import BlobServiceClient

connection_string = os.getenv("AZURE_STORAGE_CONNECTION_STRING")
blob_service = BlobServiceClient.from_connection_string(connection_string)

print("Your containers:")
for container in blob_service.list_containers():
    print(f"  - {container['name']}")
```

---

## Troubleshooting Common Issues

### All Providers

| Issue | Solution |
|-------|----------|
| "Module not found" errors | Run `pip install boto3 google-cloud-storage azure-storage-blob` |
| Authentication errors after setup | Restart terminal/IDE to reload environment variables |
| "Permission denied" | Check IAM roles/policies are correctly assigned |

### AWS-Specific

| Issue | Solution |
|-------|----------|
| "Unable to locate credentials" | Run `aws configure` again or check `~/.aws/credentials` file |
| "Access Denied" on S3 | Verify IAM user has `AmazonS3FullAccess` policy |
| Bucket name rejected | Use only lowercase letters, numbers, and hyphens |

### GCP-Specific

| Issue | Solution |
|-------|----------|
| "Could not automatically determine credentials" | Check `GOOGLE_APPLICATION_CREDENTIALS` env var is set correctly |
| "Project not found" | Run `gcloud config set project [PROJECT_ID]` |
| API not enabled | Enable Cloud Storage API in Console |

### Azure-Specific

| Issue | Solution |
|-------|----------|
| "Storage account name already taken" | Names are globally unique; add random characters |
| "AuthenticationFailed" | Regenerate connection string and update env var |
| Container not found | Verify container was created with `az storage container list` |

---

## During the Lab

### Part 1: Lifecycle Mapping (20 minutes)

**Facilitation tips:**

1. Have students work individually for 10 minutes first
2. Then pair up to compare their mappings
3. Discuss as a class — ask volunteers to share one failure mode they identified

**Key points to emphasize:**
- There's no single "correct" answer for failure modes
- Real systems have many potential failure points
- Monitoring exists to catch failures before they impact users

### Part 2: Python Ingestion (20 minutes)

**Live coding approach:**

1. Share your screen with a demo cloud account
2. Walk through the upload function for ONE provider
3. Let students implement for their own provider
4. Circulate (or use breakout rooms) to help stuck students

**Checkpoints:**
- After 5 min: Everyone should have verified cloud access
- After 15 min: Everyone should have attempted the upload
- After 20 min: Most should have validation passing

---

## Wrap-Up

### Validation Checklist

Before ending the lab, each student should confirm:

- [ ] Lifecycle mapping table is complete
- [ ] Data flow diagram is included in notebook
- [ ] File successfully uploaded to cloud storage
- [ ] Validation function confirms upload (file exists, size matches)

### Quick Verification Command

Have students run one of these to verify their upload:

**AWS:**
```bash
aws s3 ls s3://[bucket-name]/raw/customers/ --recursive
```

**GCP:**
```bash
gcloud storage ls gs://[bucket-name]/raw/customers/
```

**Azure:**
```bash
az storage blob list --container-name raw-data --account-name [account-name] --output table
```

### Cleanup Reminder

Remind students that cloud resources can incur costs if left running. For this lab:

- **S3/GCS/Blob storage:** Minimal cost, but good habit to delete test files
- **No compute resources:** Nothing to shut down from this lab

Students can keep their buckets for future labs or delete them:

```bash
# AWS - delete bucket contents and bucket
aws s3 rb s3://[bucket-name] --force

# GCP - delete bucket and contents
gcloud storage rm --recursive gs://[bucket-name]

# Azure - delete resource group (deletes everything in it)
az group delete --name data-engineering-lab-rg --yes
```

---

## Extension Activities

For students who finish early:

1. **Add retry logic** to the upload function (3 attempts with exponential backoff)
2. **Upload multiple files** — modify to upload all CSVs from a directory
3. **Add logging** — replace print statements with Python's `logging` module
4. **Cross-provider comparison** — if time permits, try uploading to a second cloud provider

---

## Post-Lab

- Collect notebooks for grading
- Note any common issues for future iterations
- Students should keep their cloud accounts configured for upcoming labs