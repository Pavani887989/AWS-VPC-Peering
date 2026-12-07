
# AWS VPC Peering

## AWS with DevOps Internship B-2

A hands-on AWS networking project focused on creating and configuring VPC Peering between two Amazon Virtual Private Clouds (VPCs), including subnet organization, EC2 instances, route tables, security groups, and connectivity testing.

---

## 1. Project Overview

Amazon Virtual Private Cloud (Amazon VPC) provides an isolated virtual network in AWS. VPC Peering enables communication between two VPCs using private IP addresses.

In this project, two VPCs were created in the AWS Asia Pacific (Sydney) region. A VPC Peering connection was established between them, and routing configurations and EC2 instances were set up to examine private network connectivity.

## 2. Project Objectives

- Create and configure two independent AWS VPCs.
- Configure public and private subnets.
- Launch EC2 instances in the configured subnets.
- Establish a VPC Peering connection between the two VPCs.
- Configure route tables for inter-VPC traffic.
- Configure security groups for network access.
- Perform SSH and ICMP connectivity tests.
- Understand AWS networking and troubleshooting concepts.

## 3. AWS Services and Technologies Used

- **Amazon VPC:** Creation and management of virtual private networks.
- **VPC Peering:** Private connectivity between two VPCs.
- **Amazon EC2:** Virtual machine instances for connectivity testing.
- **Subnets:** Network segmentation into public and private subnets.
- **Route Tables:** Traffic routing between networks.
- **Security Groups:** Network-level access control.
- **SSH:** Secure remote access to EC2 instances.
- **ICMP:** Network connectivity testing using ping.

## 4. Network Architecture

The project consists of two VPCs:

### VPC A

| Resource | Configuration |
|---|---|
| VPC Name | ewb-vpc-a |
| CIDR Block | 10.10.0.0/16 |
| Public Subnet | ewb-a-public |
| Public Subnet CIDR | 10.10.1.0/24 |
| Private Subnet | ewb-a-private |
| Private Subnet CIDR | 10.10.2.0/24 |

### VPC B

| Resource | Configuration |
|---|---|
| VPC Name | ewb-vpc-b |
| CIDR Block | 10.20.0.0/16 |
| Private Subnet | ewb-b-private |
| Private Subnet CIDR | 10.20.1.0/24 |

## 5. EC2 Instance Configuration

Three EC2 instances were configured for the project.

| Instance | Private IP Address | Instance Type |
|---|---|---|
| Bastion Host | 10.10.1.10 | t3.micro |
| App-A | 10.10.2.10 | t3.micro |
| App-B | 10.20.1.10 | t3.micro |

The Bastion Host was configured in the public subnet of VPC A. App-A and App-B were configured in private subnets.

## 6. VPC Peering Configuration

A VPC Peering connection was created between:

- Requester VPC: ewb-vpc-a
- Accepter VPC: ewb-vpc-b
- AWS Region: ap-southeast-2
- Peering Connection Name: ewb-a-b-peer

The captured AWS console evidence shows the peering connection in **Active** status.

## 7. Route Table Configuration

The captured route table configurations show the following peering routes:

| VPC | Destination CIDR | Target |
|---|---|---|
| VPC A | 10.20.0.0/16 | VPC Peering Connection |
| VPC B | 10.10.0.0/16 | VPC Peering Connection |

The VPC A public route table also shows a default route (0.0.0.0/0) through an Internet Gateway.

## 8. Security Group Configuration

Security groups were created for the Bastion Host, App-A, and App-B.

The captured configurations include SSH (TCP port 22) and ICMP Echo Request rules for the relevant instances.

Security groups control the inbound and outbound traffic permitted to EC2 instances.

## 9. Connectivity Testing and Observations

SSH access to the Bastion Host and App-A was demonstrated in the captured terminal evidence.

An ICMP ping test was performed from App-A to App-B using the private IP address 10.20.1.10.

**Observed result:** The captured test showed 4 packets transmitted, 0 packets received, and 100% packet loss.

Although the VPC Peering connection was Active and the displayed route tables contained peering routes, successful end-to-end ICMP connectivity was not demonstrated in the available evidence.

Further verification of route table associations, security group rules, and instance-level network configuration would be required to identify and resolve the connectivity issue.

## 10. Key Learnings

Through this project, I gained practical exposure to:

- AWS VPC creation and configuration.
- Public and private subnet organization.
- VPC Peering concepts and configuration.
- EC2 instance deployment.
- Route table configuration and traffic routing.
- Security group configuration.
- SSH-based remote access.
- ICMP connectivity testing.
- Basic AWS network troubleshooting.

## 11. Project Outcome

The project provided hands-on experience with AWS networking and VPC Peering.

The captured evidence confirms the creation of two VPCs, deployment of EC2 instances, an Active VPC Peering connection, and the displayed peering route configurations.

The connectivity test also highlighted the importance of validating routing and security configurations to achieve successful communication between private networks.

## 12. Project Documentation

The detailed project report, including implementation screenshots and configuration evidence, is available in this repository:

**[View AWS VPC Peering Project Report](./Pavani_EWB_AWS_VPC_Peering_Report%20(1).pdf)**

---

## Internship Details

**Internship Name:** AWS with DevOps Internship B-2

**Project Title:** AWS VPC Peering

**Prepared by:** Pavani S

**Domain:** Cloud Computing and DevOps

**Platform:** Amazon Web Services (AWS)

---

*This repository documents the project implementation and the observations recorded during testing.*
