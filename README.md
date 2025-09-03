# AWS Resource Report

A simple Bash script to quickly list common AWS resources using the **AWS CLI** and `jq`.  
Great for DevOps beginners to practice automation and for quick cloud inventory checks.  


## 📌 Features
- List all **S3 Buckets**  
- List **EC2 Instances** in a region  
- List **Lambda Functions**  
- List **IAM Users**  


## ⚙️ Prerequisites
- **AWS CLI** installed and configured (`aws configure`)  
- **jq** installed for JSON parsing  
- Execute permissions for the script  


## 🚀 Usage
Clone the repo and run the script:  

```bash
git clone https://github.com/harshjha-dev/aws-resource-report.git
cd aws-resource-report

chmod +x aws-resource-report.sh
./aws-resource-report.sh

## 📄 Sample Output

```bash
**Listing S3 Buckets:**
2025-07-20  my-sample-bucket
2025-06-15  backup-bucket

**Listing EC2 Instances:**
i-0abcd1234efgh5678
i-0hijk9876lmnop5432

**Listing Lambda Functions:**
FunctionName: sample-lambda

**Listing IAM Users:**
UserName: admin
UserName: developer

