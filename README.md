# AWS VPC Peering Project

## Project Overview

This project demonstrates how to connect two separate Amazon Virtual Private Clouds (VPCs) using AWS VPC Peering.

The infrastructure includes public and private subnets, EC2 instances, an Internet Gateway, route tables, and security groups.

## AWS Services Used

- Amazon VPC
- VPC Peering
- Amazon EC2
- Internet Gateway
- Route Tables
- Security Groups
- Network ACLs
- AWS CloudTrail

## Network Architecture

| Resource | CIDR / Private IP |
|---|---|
| VPC A | `10.10.0.0/16` |
| VPC B | `10.20.0.0/16` |
| Public Subnet A | `10.10.1.0/24` |
| Private Subnet A | `10.10.2.0/24` |
| Private Subnet B | `10.20.1.0/24` |
| Bastion Host | `10.10.1.10` |
| App-A | `10.10.2.10` |
| App-B | `10.20.1.10` |

## Implementation

1. Created two separate VPCs.
2. Configured public and private subnets.
3. Attached an Internet Gateway to VPC A.
4. Created and activated a VPC Peering connection.
5. Configured route tables for communication between VPCs.
6. Created security groups to control SSH and ICMP traffic.
7. Launched three EC2 instances:
   - Bastion Host
   - App-A
   - App-B
8. Reviewed network access using AWS Console and CloudTrail.

## Routing Configuration

**VPC A Private Route Table**

Destination: `10.20.0.0/16` → VPC Peering

**VPC B Private Route Table**

Destination: `10.10.0.0/16` → VPC Peering

**VPC A Public Route Table**

Destination: `0.0.0.0/0` → Internet Gateway

Destination: `10.20.0.0/16` → VPC Peering

## Project Status

- VPCs created.
- EC2 instances launched.
- VPC Peering connection active.
- Route tables configured.
- Security groups configured.
- Final SSH login and end-to-end connectivity tests are still being validated.

## Learning Outcomes

- Understanding AWS VPC networking.
- Configuring VPC Peering.
- Understanding public and private subnets.
- Configuring route tables.
- Managing EC2 security groups.
- Understanding Bastion Host access.
- Troubleshooting AWS connectivity.

## Region

AWS Asia Pacific (Mumbai): `ap-south-1`

---

**Project Type:** AWS Cloud Networking Lab  
**Platform:** Amazon Web Services (AWS)
