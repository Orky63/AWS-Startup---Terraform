# AWS-Startup---Terraform

AWS VPC Architecture & CDK Deployment
Overview

This project provisions a secure AWS infrastructure using AWS CDK (TypeScript). It demonstrates best practices for networking, security, and cost optimization.

Architecture

The infrastructure includes:

VPC across 2 Availability Zones
Public Subnets (1 per AZ) for EC2
Private Subnets (1 per AZ) for RDS
EC2 Instance in public subnet
RDS Instance in private subnet
Security Groups controlling access
No NAT Gateway (cost optimization)
Network Design
EC2 is publicly accessible via SSH (restricted to your IP)
RDS is not publicly accessible
EC2 communicates with RDS within the VPC
Least-privilege security group rules enforced
Infrastructure (AWS CDK)

Implemented using TypeScript CDK:

VPC with 2 AZs
2 Public Subnets (1 per AZ)
2 Private Subnets (1 per AZ)
EC2 instance (t2.micro)
RDS instance (db.t3.micro)
Security Groups for EC2 and RDS
IAM roles and policies for required access
Testing

Validate the setup by confirming:

EC2 can connect to RDS successfully
RDS is not accessible from the public internet
Security groups restrict access correctly
Infrastructure can be destroyed and recreated reliably
