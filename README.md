# AWS VPC Peering – Secure Communication Between Two VPCs

 AWS-VPC-Peering/
│
├── README.md
│
├── documentation/
│   └── AWS_VPC_Peering_Project_Report.pdf
│
├── architecture/
│   └── vpc-peering-architecture.png
│
└── screenshots/
    ├── vpc-configuration/
    ├── ec2-instances/
    ├── route-tables/
    ├── security-groups/
    ├── vpc-peering/
    ├── connectivity-tests/
    └── cleanup/
## Project Overview

This project demonstrates how to establish secure private IPv4 communication between two Amazon Virtual Private Clouds (VPCs) using an AWS VPC Peering Connection.

The architecture uses two VPCs, three EC2 instances, public and private subnets, route tables, security groups, and a bastion host to enable controlled communication between resources.

The primary objective is to establish private connectivity between application instances located in separate VPCs without exposing them directly to the public internet.

## Project Details

| Information            | Details               |
| ---------------------- | --------------------- |
| Project Title          | AWS VPC Peering       |
| Name                   | Anuj Sajankar         |
| Batch                  | 1                     |
| Organization / Program | EWB AWS Internship    |
| Cloud Platform         | Amazon Web Services   |
| AWS Region             | Asia Pacific (Mumbai) |
| Region Code            | ap-south-1            |
| Operating System       | Amazon Linux 2023     |
| EC2 Instance Type      | t3.micro              |

## Architecture Overview

The project consists of two VPCs connected through a private VPC Peering Connection.

### Network Architecture

**VPC A – 10.10.0.0/16**

- Public Subnet: 10.10.1.0/24
- Private Subnet: 10.10.2.0/24
- Bastion Host: 10.10.1.10
- Application Instance A: 10.10.2.10
- Internet Gateway attached

**VPC B – 10.20.0.0/16**

- Private Subnet: 10.20.1.0/24
- Application Instance B: 10.20.1.10
- No Internet Gateway

### Architecture Components

1. Two non-overlapping Amazon VPCs.
2. Three EC2 instances.
3. One VPC Peering Connection.
4. One Internet Gateway attached to VPC A.
5. Three subnet configurations.
6. Three custom route tables.
7. Three security groups.
8. Bastion-host-based SSH administration.

## AWS Resource Configuration

| Resource         | Name          | CIDR / Private IP |
| ---------------- | ------------- | ----------------- |
| VPC A            | ewb-vpc-a     | 10.10.0.0/16      |
| VPC B            | ewb-vpc-b     | 10.20.0.0/16      |
| Public Subnet A  | ewb-a-public  | 10.10.1.0/24      |
| Private Subnet A | ewb-a-private | 10.10.2.0/24      |
| Private Subnet B | ewb-b-private | 10.20.1.0/24      |
| Bastion Host     | ewb-bastion   | 10.10.1.10        |
| Application A    | ewb-app-a     | 10.10.2.10        |
| Application B    | ewb-app-b     | 10.20.1.10        |

## VPC Peering Configuration

A VPC Peering Connection named `ewb-a-b-peer` was established between VPC A and VPC B.

**Peering Connection Details:**

- Connection Name: ewb-a-b-peer
- Connection ID: pcx-08507ee2d860e5815
- Requester: ewb-vpc-a
- Accepter: ewb-vpc-b
- Status during testing: Active
- Region: ap-south-1

Both VPC CIDR blocks are non-overlapping, allowing private communication through the peering connection.

## Route Table Configuration

Three custom route tables were configured.

| Route Table      | Destination  | Target           |
| ---------------- | ------------ | ---------------- |
| ewb-rt-a-public  | 0.0.0.0/0    | Internet Gateway |
| ewb-rt-a-public  | 10.20.0.0/16 | VPC Peering      |
| ewb-rt-a-private | 10.20.0.0/16 | VPC Peering      |
| ewb-rt-b-private | 10.10.0.0/16 | VPC Peering      |

The route tables provide the forward and return paths required for communication between the two VPCs.

## Security Configuration

Security groups were configured to restrict inbound traffic and permit only the required communication.

### Security Groups

- **ewb-sg-bastion:** Allows SSH access from the administrator's public IPv4 address.
- **ewb-sg-app-a:** Allows SSH from the bastion host and ICMP communication from App-B.
- **ewb-sg-app-b:** Allows SSH from the bastion host and ICMP communication from App-A.

### Security Measures

- SSH communication uses TCP port 22.
- Private application instances do not have public IPv4 addresses.
- SSH and ICMP are not exposed to `0.0.0.0/0`.
- Private instances are administered through the bastion host.

## SSH Administration

The bastion host acts as the public entry point for accessing private EC2 instances.

The administration workflow includes:

1. Establishing an SSH connection from the administrator's laptop to the bastion host.
2. Accessing Application A through its private IPv4 address.
3. Accessing Application B through the bastion-host session.
4. Verifying private instance connectivity without assigning public IPv4 addresses to application instances.

## Connectivity Testing and Verification

The project was validated using ICMP ping tests and SSH connectivity checks.

| Test                 | Observed Result                                |
| -------------------- | ---------------------------------------------- |
| App-A to App-B       | 4 packets received, 0% packet loss             |
| App-B to App-A       | 4 packets received, 0% packet loss             |
| Private SSH          | Successful SSH session to App-B                |
| Public IP Isolation  | Both application instances have no public IPv4 |
| Connectivity Failure | 100% packet loss observed during a test        |
| Recovery Test        | 4 packets received, 0% packet loss             |

The testing demonstrates successful bidirectional private communication between the two VPCs.

## Important AWS Concepts Demonstrated

- Amazon Virtual Private Cloud (VPC)
- VPC Peering
- CIDR Addressing
- Public and Private Subnets
- Amazon EC2
- Internet Gateway
- Route Tables and Subnet Associations
- Security Groups
- Bastion Host
- SSH Administration
- ICMP Connectivity Testing
- Forward and Return Routing
- AWS Resource Cleanup

## Project Cleanup

After successful testing and evidence collection, the AWS lab resources were removed.

The cleanup process included:

- Terminating all three EC2 instances.
- Deleting the lab key pair.
- Deleting custom route tables.
- Deleting the VPC Peering Connection.
- Deleting custom security groups.
- Deleting the project subnets.
- Detaching the Internet Gateway.
- Removing the VPC resources.

**Note:** The project environment was removed after completion. The configuration details in this repository describe the completed project and are historical.

## Learning Outcomes

Through this project, I gained practical experience in:

1. Designing and configuring AWS VPC networks.
2. Establishing private communication between separate VPCs.
3. Configuring route tables and subnet associations.
4. Deploying EC2 instances in public and private subnets.
5. Implementing bastion-host-based SSH administration.
6. Applying security group rules for controlled network access.
7. Troubleshooting connectivity and routing issues.
8. Performing AWS resource cleanup.

## Project Documentation

The accompanying project report contains:

- AWS architecture diagram.
- VPC and subnet configuration screenshots.
- EC2 instance deployment evidence.
- Route table configurations.
- Security group configurations.
- VPC Peering Connection details.
- SSH terminal evidence.
- Connectivity testing screenshots.
- AWS resource cleanup evidence.

## Author

**Anuj Sajankar**

AWS VPC Peering – EWB AWS Internship Project

---

*This project was developed as part of practical AWS cloud networking and infrastructure learning.*
 
