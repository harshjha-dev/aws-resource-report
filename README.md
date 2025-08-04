# AWS Resource Report Script

This is a simple Bash script to list AWS resources using the AWS CLI.

## Features
- List all **S3 buckets**
- List all **EC2 instance IDs** in a specific region
- List all **Lambda functions**
- List all **IAM users**

## Prerequisites
- AWS CLI installed and configured (`aws configure`)
- `jq` installed for JSON parsing

## Usage
```bash
./aws-resource-report.sh

# example output:

print list of s3 buckets
2025-07-20  my-sample-bucket

print Ec2 Instance Ids:
i-0abcd1234efgh5678

print list of lambda functions
FunctionName: sample-lambda

print list of iam users
UserName: admin

# AUTHOR 
 HARSH JHA
 DATE: 08/04/2025
