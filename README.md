# AWS Disaster Recovery and Business Continuity Lab

## Project Overview

This project demonstrates the implementation of a cloud-based Disaster Recovery (DR) and Business Continuity solution using Amazon Web Services (AWS).

The objective is to build a primary production environment in the Mumbai region and establish a recovery environment in the Singapore region.

The project focuses on protecting application files and business data through backup, cross-region recovery, and restoration procedures.

## Project Objectives

- Deploy a primary web server using Amazon EC2.
- Host a sample company portal using Apache HTTP Server.
- Prepare sample business data for backup and recovery exercises.
- Implement backup and restoration strategies.
- Configure cross-region backup and recovery.
- Simulate server and data failures.
- Measure Recovery Point Objective (RPO) and Recovery Time Objective (RTO).
- Demonstrate business continuity through recovery procedures.

## AWS Regions

| Environment | AWS Region |
|---|---|
| Primary | Mumbai (ap-south-1) |
| Recovery | Singapore (ap-southeast-1) |

## Technologies and Services

- Amazon EC2
- Amazon VPC
- Amazon EBS
- Amazon S3
- AWS Backup
- AWS IAM
- Amazon CloudWatch
- Amazon SNS
- Red Hat Enterprise Linux 10
- Apache HTTP Server
- Linux Firewall (firewalld)
- SELinux

Additional services may be introduced as the project progresses.

## Project Progress

### Phase 1 – Architecture Planning
- Defined the primary and recovery regions.
- Planned the disaster recovery architecture.

### Phase 2 – Primary AWS Networking
- Created a custom VPC.
- Configured public and private subnets.
- Created and attached an Internet Gateway.
- Configured route tables.
- Created a security group.
- Created an EC2 key pair and IAM role.

### Phase 3 – Primary Server Preparation
- Launched a RHEL 10 EC2 instance.
- Updated operating system packages.
- Configured firewalld.
- Installed and configured Apache HTTP Server.
- Deployed a sample company portal.
- Verified SELinux security context.
- Tested external website accessibility.
- Created sample business data.
- Verified Apache access logs.

### Phase 4 – S3 Backup and Recovery
- Created a private S3 bucket in the Mumbai region.
- Enabled S3 Versioning and server-side encryption (SSE-S3).
- Configured S3 access through an EC2 IAM role.
- Installed AWS CLI Version 2 on the RHEL 10 server.
- Verified IAM-based authentication from EC2.
- Created an organized S3 backup structure.
- Backed up Apache website files to S3.
- Backed up business configuration and customer data to S3.
- Verified uploaded backup objects.
- Tested website and business data restoration.
- Tested S3 Versioning by uploading a modified file.
- Successfully recovered the original file version.

## Repository Structure

The repository will be organized into the following sections as the project develops:

```text
architecture/
infrastructure/
server-configuration/
application/
backup/
disaster-recovery/
screenshots/
results/
```

## Project Status

**In Progress**

The primary RHEL web server is operational. Backup configuration and disaster recovery implementation are the upcoming milestones.

## Disclaimer

This is a hands-on learning project developed in an AWS environment. Sample company and customer information is fictional.
