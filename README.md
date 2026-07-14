# Cloud Security Auditor for AWS

## Internship Task

Cloud Security Auditor for AWS

## Description

This project is a Python-based Cloud Security Auditor developed for AWS. It performs basic security checks using the AWS SDK for Python (Boto3).

The tool helps users review their AWS environment by listing S3 buckets, IAM users, and checking the account password policy.

## Features

- Lists all S3 buckets
- Lists IAM users
- Displays AWS account password policy
- Handles missing AWS credentials gracefully
- Beginner-friendly Python project

## Technologies Used

- Python 3
- AWS SDK for Python (Boto3)

## Requirements

Install the required package:

```bash
pip install boto3
```

## How to Run

```bash
python cloud_security_auditor.py
```

## Sample Output

```
============================================================
        CLOUD SECURITY AUDITOR FOR AWS
============================================================

[1] Checking S3 Buckets...
Total Buckets: 2
Bucket Name : my-project-bucket
Bucket Name : backup-files

[2] Checking IAM Users...
Total Users: 1
User : admin

[3] Checking Password Policy...
Minimum Password Length : 8
Require Uppercase       : True
Require Lowercase       : True
Require Numbers         : True
Require Symbols         : True

============================================================
AWS SECURITY AUDIT COMPLETED
============================================================
```

## Project Structure

```
Cloud-Security-Auditor/
│── cloud_security_auditor.py
│── requirements.txt
│── README.md
```

## Intern ID

Replace this with your CodeTech Intern ID.

```
Intern ID: YOUR_INTERN_ID
```

## Author

**Fahima Farkath U**
