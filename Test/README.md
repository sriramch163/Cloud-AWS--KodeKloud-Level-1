# AWS Certificate Examination - Practice Test

This directory contains a comprehensive AWS certification practice examination consisting of 10 hands-on tasks designed to test fundamental AWS skills and knowledge.

## 🎯 Examination Overview

This practice test simulates a real AWS certification examination environment with practical tasks covering core AWS services. Each task must be completed using the AWS Console with provided credentials.

## 📋 Test Structure

### Access Credentials
- Use `showcreds` command in the aws-client terminal to retrieve:
  - AWS Console URL
  - Username
  - Password
- **Region**: All tasks must be performed in `us-east-1` (N. Virginia)

## 📝 Examination Tasks

### Task 1: EBS Volume Management
**Objective**: Create and attach EBS volume to EC2 instance
- Create gp3 volume (2 GiB) named `devops-volume-t1q4`
- Attach to existing instance `devops-ec2-t1q4`
- Device: `/dev/sdb`

### Task 2: EC2 Instance Deployment
**Objective**: Create key pair and launch EC2 instance with stop protection
- Create key pair: `devops-kp-t1q1`
- Launch instance: `devops-ec2-t1q1` (t2.micro, Amazon Linux 2)
- Enable stop protection

### Task 3: IAM Policy Management
**Objective**: Create and configure IAM policy
- Create custom IAM policy with specific permissions
- Attach policy to designated resources

### Task 4: IAM User and Group Management
**Objective**: Create IAM user and group structure
- Create IAM user with specific configurations
- Assign user to appropriate group

### Task 5: RDS Database Instance
**Objective**: Deploy publicly accessible RDS instance
- Create MySQL database instance
- Configure public accessibility
- Set up proper security and storage settings

### Task 6: RDS Advanced Configuration
**Objective**: Create RDS instance with specific storage type
- Deploy database with custom storage configuration
- Configure advanced database settings

### Task 7: S3 Bucket Operations
**Objective**: Create S3 bucket and upload objects
- Create S3 bucket with specific naming
- Upload and manage objects

### Task 8: S3 Security Configuration
**Objective**: Create private S3 bucket with CLI operations
- Create private bucket with blocked public access
- Perform CLI operations for bucket management

### Task 9: VPC Network Setup
**Objective**: Create VPC with custom CIDR block
- Create VPC: `devops-vpc-t5q1`
- Configure IPv4 CIDR block

### Task 10: VPC with Internet Gateway
**Objective**: Create VPC and attach Internet Gateway
- Create VPC: `devops-vpc-t5q2`
- Create IGW: `devops-ig-t5q2`
- Attach IGW to VPC

## 📁 Task Structure

Each task directory contains:
```
Task - X/
├── Task/
│   └── task.png        # Task requirements and objectives
├── Steps/
│   ├── *.png          # Step-by-step execution screenshots
│   └── ...
└── steps.txt          # Detailed written instructions
```

## ⏱️ Examination Guidelines

1. **Time Management**: Allocate appropriate time for each task
2. **Verification**: Each task includes verification steps
3. **Documentation**: Follow exact naming conventions specified
4. **Region Consistency**: Ensure all resources are created in `us-east-1`
5. **Credential Management**: Use provided credentials via `showcreds`

## 🔍 Verification Process

Each task includes specific verification criteria:
- Resource naming conventions
- Configuration parameters
- Security settings
- Operational status

## 📊 Skills Assessment

This examination tests proficiency in:
- **Compute Services**: EC2 instance management, key pairs, security
- **Storage Services**: EBS volumes, S3 buckets, data management
- **Database Services**: RDS deployment and configuration
- **Networking**: VPC setup, internet gateways, CIDR configuration
- **Security & Identity**: IAM users, groups, policies, permissions
- **CLI Operations**: AWS CLI commands and automation

## 🎓 Learning Outcomes

Upon completion, candidates will demonstrate:
- Practical AWS service deployment skills
- Understanding of AWS security best practices
- Ability to navigate AWS Console efficiently
- Knowledge of resource naming and tagging conventions
- Proficiency in both console and CLI operations

## 📋 Prerequisites

- Basic understanding of AWS services
- Familiarity with AWS Console navigation
- Knowledge of networking concepts
- Understanding of cloud security principles

---

*This practice examination provides hands-on experience with real-world AWS scenarios commonly found in certification tests.*