# Lab 01: Mapping the AI Data Lifecycle

**Module:** Introduction to AI-Powered Data Engineering  
**Duration:** 60 minutes  
**Difficulty:** Intermediate (includes exploration beyond lecture content)

---

## Learning Objectives

By completing this lab, you will be able to:
- Map a complete AI data lifecycle from ingestion to monitoring
- Identify each component (data source, storage, transformation, model, and monitoring)
- Write a Python script to move sample data from a local file to cloud storage
- Validate successful data transfer using cloud console or CLI

---

## Prerequisites

Before starting this lab, ensure you have:
- [ ] Python 3.10+ installed
- [ ] Cloud provider account set up (AWS, GCP, or Azure)
- [ ] Cloud CLI installed and configured (`aws`, `gcloud`, or `az`)
- [ ] Required Python packages installed (see `requirements.txt`)

---

## Scenario

You are a data engineer at **RetailPulse**, a mid-sized e-commerce company. The data science team wants to build a customer churn prediction model, but there's no data infrastructure in place.

Your first task is to:
1. Understand and document the end-to-end data lifecycle for this ML use case
2. Build a proof-of-concept data ingestion script that moves customer data to cloud storage

This lab simulates the first step of building production data infrastructure: **getting data from source systems into a cloud data lake**.

---

## Part 1: Lifecycle Mapping (20 minutes)

### Task 1.1: Identify Lifecycle Components

Using the scenario above, complete the lifecycle mapping table in your notebook. For each stage, identify:
- **What happens** at this stage
- **What data** is involved
- **What could go wrong** (potential failure modes)

| Stage | What Happens | Data Involved | Potential Failures |
|-------|--------------|---------------|-------------------|
| Ingestion | | | |
| Storage | | | |
| Transformation | | | |
| Serving | | | |
| Monitoring | | | |

### Task 1.2: Diagram the Flow

In your notebook, create a simple text-based or code-generated diagram showing how data flows through the system. Include:
- Data sources (where does customer data come from?)
- Storage layers (raw vs. processed)
- The ML model as a consumer
- Feedback loop from monitoring

**Hint:** You can use Python libraries like `matplotlib` or simple ASCII art.

---

## Part 2: Cloud Storage Setup (15 minutes)

### Task 2.1: Create a Cloud Storage Bucket

Create a storage bucket/container in your cloud provider to serve as the **raw data landing zone**.

#### AWS S3
```bash
# Create bucket (replace with unique name)
aws s3 mb s3://retailpulse-raw-data-<your-initials>-<date>

# Verify creation
aws s3 ls
```

#### GCP Cloud Storage
```bash
# Create bucket (replace with unique name and your project ID)
gcloud storage buckets create gs://retailpulse-raw-data-<your-initials>-<date> \
    --location=us-central1

# Verify creation
gcloud storage buckets list
```

#### Azure Blob Storage
```bash
# Create resource group (if not exists)
az group create --name retailpulse-rg --location eastus

# Create storage account (name must be globally unique, 3-24 chars, lowercase)
az storage account create \
    --name retailpulseraw<yourinitials> \
    --resource-group retailpulse-rg \
    --location eastus \
    --sku Standard_LRS

# Create container
az storage container create \
    --name raw-data \
    --account-name retailpulseraw<yourinitials>
```

### Task 2.2: Verify Access

Confirm you can access your bucket programmatically by listing its contents (should be empty):

```python
# You'll implement this verification in the notebook
```

---

## Part 3: Data Ingestion Script (25 minutes)

### Task 3.1: Explore the Source Data

The dataset `customers.csv` represents customer data exported from RetailPulse's CRM system. Before writing your ingestion script:

1. Load the data and examine its structure
2. Check for data quality issues (missing values, data types)
3. Document what you find

### Task 3.2: Implement the Ingestion Function

Write a Python function that:
1. Reads the local CSV file
2. Uploads it to your cloud storage bucket
3. Returns a success/failure status with metadata

**Requirements:**
- Handle file not found errors gracefully
- Log the upload timestamp
- Verify the upload was successful

### Task 3.3: Add Basic Validation

Extend your function to validate that:
- The uploaded file size matches the local file size
- The file exists in cloud storage after upload

---

## Deliverables

By the end of this lab, you should have:

1. **Completed lifecycle mapping table** with all five stages documented
2. **Data flow diagram** (text-based or visual)
3. **Working Python script** that uploads data to cloud storage
4. **Validation output** confirming successful upload

---

## Submission Checklist

- [ ] Lifecycle table completed with failure modes identified
- [ ] Data flow diagram included
- [ ] Ingestion script runs without errors
- [ ] Data successfully uploaded to cloud storage
- [ ] Upload validation passes

---

## Hints

- **Stuck on cloud authentication?** Check that your CLI is configured with `aws configure`, `gcloud auth login`, or `az login`
- **Bucket name already taken?** Bucket names are globally unique. Add random characters or your initials.
- **Import errors?** Make sure you've installed packages from `requirements.txt`

---

## Extension Challenges (Optional)

If you finish early, try these additional challenges:

1. **Add retry logic:** Modify your upload function to retry 3 times if the upload fails
2. **Parameterize the destination:** Allow the bucket name and path to be passed as arguments
3. **Add logging:** Use Python's `logging` module instead of print statements
4. **Upload multiple files:** Modify the script to upload all CSV files from a directory

---

## Grading Rubric

| Criteria | Does Not Meet (1.0-2.0) | Meets Expectations (3.0) | Exceeds Expectations (4.0) |
|----------|------------------------|--------------------------|---------------------------|
| Lifecycle Mapping | Missing stages or incomplete descriptions | All 5 stages documented with data and failures | Includes specific, realistic failure scenarios |
| Data Flow Diagram | Missing or incorrect flow | Correct flow with all components | Includes feedback loops and clear labels |
| Ingestion Script | Does not run or fails to upload | Successfully uploads with basic error handling | Includes retry logic, logging, and validation |
| Validation | No validation attempted | File existence verified | Size verification and metadata comparison |