# Cloud (AWS) KodeKloud Level - 1

This repository contains comprehensive AWS hands-on labs and practice exercises from KodeKloud covering fundamental AWS services and operations. The content is organized into practical tasks with step-by-step instructions, screenshots, and verification steps designed for the KodeKloud learning platform.

## 📋 Overview

This collection includes 40+ AWS tasks covering essential cloud services including EC2, S3, VPC, IAM, RDS, and more. Each task includes detailed instructions, visual guides, and verification steps to ensure successful completion.

## 🗂️ Repository Structure

### Core AWS Services Labs
- **EC2 (Elastic Compute Cloud)**: Instance management, key pairs, security groups, AMI creation
- **S3 (Simple Storage Service)**: Bucket operations, data transfer, versioning, access control
- **VPC (Virtual Private Cloud)**: Network configuration, subnets, internet gateways, CIDR blocks
- **IAM (Identity and Access Management)**: Users, groups, roles, policies, permissions
- **RDS (Relational Database Service)**: Database instances, snapshots, engine upgrades
- **EBS (Elastic Block Store)**: Volume creation, attachment, snapshots

### Task Categories

#### EC2 Operations
- Launch EC2 Instance
- Launch EC2 Instance via AWS CLI
- Change EC2 Instance Type
- Modify EC2 Instance Type via AWS CLI
- Terminate EC2 Instance
- Delete EC2 Instance via AWS CLI
- Enable Stop Protection for EC2 Instance
- Enable Termination Protection for EC2 Instance
- Create AMI from EC2 Instance

#### Storage Management
- Create GP3 Volume
- Attach Volume to EC2 Instance
- Create Volume Snapshot
- Allocate Elastic IP
- Attach Elastic IP to EC2 Instance
- Attach Elastic Network Interface to EC2 Instance

#### S3 Operations
- Create Public S3 Bucket
- Create Private S3 Bucket
- Create Private S3 Bucket via AWS CLI
- Transfer Data to Existing S3 Bucket
- Copy and Delete S3 Bucket Data
- Enable Versioning for S3 Bucket

#### Networking
- Create VPC
- Define VPC CIDR
- Implement VPC IPv6
- Create Subnet
- Create Security Group
- Delete VPC

#### IAM Management
- Create IAM User
- Create IAM Group
- Create IAM Role for EC2 with Policy Attachment
- Attach IAM Policy to IAM User
- Create Read-Only IAM Policy for EC2 Console Access
- Delete IAM Group
- Delete IAM Role

#### Database Services
- Create Publicly Accessible RDS Instance
- Create Snapshot of RDS Instance
- Enable Delete Protection for RDS Instance
- Delete RDS Instance
- Upgrade RDS MySQL Engine Version via AWS Console

#### Key Management
- Create Key Pair

## 🧪 Test Directory

The `/Test` directory contains a comprehensive certificate examination simulation with 10 practical tasks covering:
- EBS volume operations
- EC2 instance management
- IAM policy and user management
- RDS database operations
- S3 bucket configurations
- VPC and networking setup

## 📁 Directory Structure

Each task follows a consistent structure:
```
Task Name/
├── Task/           # Task description and requirements
├── Steps/          # Step-by-step execution screenshots
├── Commands/       # CLI commands (where applicable)
├── README.md       # Task-specific documentation
├── steps.txt       # Detailed written instructions
└── Verify.png      # Verification screenshots
```

## 🚀 Getting Started

1. **Prerequisites**: KodeKloud account and access to AWS lab environment
2. **Platform**: All tasks are designed for the KodeKloud hands-on lab environment
3. **Access**: Use `showcreds` command in KodeKloud environment to get AWS console credentials
4. **Region**: Most tasks are performed in `us-east-1` (N. Virginia)
5. **Navigation**: Each task includes complete step-by-step instructions with visual guides

## 📖 Usage Instructions

1. Navigate to the desired task directory
2. Review the task requirements in the `Task/` folder
3. Follow the step-by-step instructions in `steps.txt`
4. Reference screenshots in the `Steps/` folder for visual guidance
5. Verify completion using provided verification steps

## 🎯 Learning Objectives

- Master fundamental AWS services and their configurations
- Understand AWS console navigation and CLI operations
- Learn security best practices for cloud resources
- Gain hands-on experience with real-world AWS scenarios
- Prepare for AWS certification examinations

## 📝 Notes

- All tasks include detailed verification steps
- Screenshots provided for visual reference
- Both console and CLI approaches covered where applicable
- Tasks designed for practical, hands-on learning
- Suitable for AWS beginners to intermediate users

## 🏫 About KodeKloud

KodeKloud is a hands-on learning platform that provides practical cloud computing and DevOps training through interactive labs and real-world scenarios. This collection represents Level 1 AWS content from their comprehensive cloud curriculum.

### KodeKloud Features:
- Interactive hands-on labs with real AWS environments
- Step-by-step guided learning with visual aids
- Practical scenarios based on industry requirements
- Comprehensive verification and validation steps
- Progressive skill building from beginner to advanced levels

---

*This repository serves as a comprehensive guide for AWS fundamentals and practical cloud operations through KodeKloud's structured learning approach.*