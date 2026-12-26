# AWS Secure Multi-Tier Web Application Architecture

A hands-on AWS project implementing a secure multi-tier network architecture using Amazon VPC, EC2, Nginx, MariaDB, Security Groups and Network ACLs.

## 1. Project Overview

The objective of this project is to design and implement a secure AWS network with public and private subnets, controlled network access, a bastion host and database connectivity.

## 2. Architecture Diagram

![AWS Multi-Tier Architecture](aws_multi_tier_architecture.png)

## 3. AWS Services Used

- Amazon VPC
- Amazon EC2
- Internet Gateway
- Public and Private Subnets
- Route Tables
- Security Groups
- Network ACLs
- Nginx Web Server
- MariaDB Database Server

## 4. Network Configuration

| Component | Configuration |
|---|---|
| VPC | 10.0.0.0/16 |
| Public Subnet | 10.0.1.0/24 |
| Private Subnet | 10.0.2.0/24 |
| Region | ap-south-1 (Mumbai) |
| Web Server | EC2 with Nginx |
| Bastion Host | EC2 |
| Database Server | EC2 with MariaDB |

## 5. Security Configuration

### Web Server Security Group
- SSH (22): Restricted to administrator's IP.
- HTTP (80): Allowed from the Internet.
- HTTPS (443): Allowed from the Internet.

### Database Security Group
- MySQL (3306): Allowed from the Web Server Security Group.
- SSH (22): Allowed from the Bastion Security Group.
- No public database access.

### Network ACLs
Separate Network ACL rules were configured for the public and private subnets to control inbound and outbound traffic.

## 6. Implementation

1. Created the VPC and public/private subnets.
2. Created and attached the Internet Gateway.
3. Configured public and private route tables.
4. Launched the Web Server, Bastion Host and Database Server.
5. Configured Security Groups and Network ACLs.
6. Installed and verified Nginx.
7. Installed and configured MariaDB.
8. Established SSH access through the Bastion Host.
9. Tested connectivity between the Web Server and Database Server.

## 7. Testing and Verification

- Nginx welcome page successfully accessed through the Web Server's public IP.
- Database Server configured without a public IP.
- Bastion-to-Database SSH connection verified.
- MariaDB service verified as active and running.
- Web Server-to-Database connectivity successfully tested on TCP port 3306.

## 8. Project Evidence

Implementation screenshots are available in this repository.
The evidence covers:
- VPC and subnet configuration
- Internet Gateway and route tables
- EC2 instances
- Security Groups and Network ACLs
- Bastion Host and database configuration
- MariaDB service status
- Web Server-to-Database connectivity

## 9. Learning Outcomes

- Understanding AWS VPC networking.
- Configuring public and private subnets.
- Implementing route tables and Internet Gateway.
- Applying Security Groups and Network ACLs.
- Using a Bastion Host for controlled SSH access.
- Deploying and testing a multi-tier application network.

---
