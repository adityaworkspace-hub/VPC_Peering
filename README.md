AWS Multi-VPC Architecture with VPC Peering

Project Overview

This project demonstrates how to build a secure multi-VPC network in the eu-west-1 (Ireland) region with:

* Two Custom VPCs
* Public Subnets
* Private Subnets
* VPC Peering Connection
* Internet Gateways
* AWS Managed NAT Gateway
* Custom EC2 NAT Instance
* Route Tables
* EC2 Web Servers
* EC2 Private Database Servers

The goal is to:

* Enable secure, private communication between isolated backend servers located in entirely different VPCs using a VPC Peering connection.
* Allow the Public EC2 instances to access the Internet directly.
* Allow the Private EC2 instances to access the Internet securely (using a NAT Gateway in VPC-01 and a NAT Instance in VPC-02).
* Keep the private servers isolated from direct Internet access.

![VPC Peering Architecture](Screenshots/VPC%20PEERING%20ARCHITECTURE.jpg)




Services Used

* Amazon VPC
* Amazon EC2
* VPC Peering Connections
* Internet Gateway
* NAT Gateway
* Elastic IP
* Route Tables
* Security Groups
* MobaXterm

Network Details

| Resource | CIDR |
| --- | --- |
| VPC-01 | 192.168.0.0/16 |
| VPC-01 Public Subnet | 192.168.1.0/24 |
| VPC-01 Private Subnet | 192.168.2.0/24 |
| VPC-02 | 172.20.0.0/16 |
| VPC-02 Public Subnet | 172.20.1.0/24 |
| VPC-02 Private Subnet | 172.20.2.0/24 |

Step 1 - Create Custom VPCs

Created two custom VPCs with the following CIDR blocks:

VPC-01: 192.168.0.0/16
VPC-02: 172.20.0.0/16

Step 2 - Create Subnets for VPC-01

Created the Public and Private Subnets for the first VPC.

Step 3 - Create Subnets for VPC-02

Created the Public and Private Subnets for the second VPC.

Step 4 - Create Internet Gateways

Created and attached separate Internet Gateways to both VPC-01 and VPC-02.

Step 5 - Set Up NAT Gateway & NAT Instance

Allocated an Elastic IP and created an AWS Managed NAT Gateway in VPC-01's Public Subnet.
Launched and configured a custom EC2 NAT Instance in VPC-02's Public Subnet.

Step 6 - Establish VPC Peering Connection

Created a VPC Peering connection between VPC-01 (Requester) and VPC-02 (Accepter) and accepted the connection.

Step 7 - Configure Route Tables

Updated the route tables to handle Internet traffic and cross-VPC traffic via the Peering Connection (PCX).

**VPC-01 Private Route Table:**

| Destination | Target |
| --- | --- |
| 192.168.0.0/16 | local |
| 172.20.0.0/16 | VPC Peering Connection (PCX) |
| 0.0.0.0/0 | NAT Gateway |

**VPC-02 Private Route Table:**

| Destination | Target |
| --- | --- |
| 172.20.0.0/16 | local |
| 192.168.0.0/16 | VPC Peering Connection (PCX) |
| 0.0.0.0/0 | NAT Instance |

Step 8 - Launch EC2 Instances

Launched Web Servers in both Public Subnets and isolated Private Servers in both Private Subnets.

Connectivity Test

Verified the following:

* Successfully connected to the Public EC2 instances using SSH in MobaXterm.
* Confirmed that the Private EC2 instances have no public IP addresses.
* Successfully pinged VPC-02's Private Server from VPC-01's Private Server using their private IP addresses to verify the VPC Peering connection.
* Verified outbound Internet access from the Private EC2 instances.

Learning Outcomes

* Configured a multi-VPC environment on AWS.
* Successfully established and routed traffic through a VPC Peering Connection.
* Handled advanced custom routing for both internal (PCX) and external (IGW/NAT) traffic.
* Understood the practical deployment differences between a Managed NAT Gateway and a NAT Instance.
* Implemented secure AWS networking using AWS best practices.

Author

ADITYA MANIVANNAN

AWS Cloud | DevOps Engineer
