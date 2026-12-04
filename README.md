# AWS VPC Network Architecture with Secure EC2 Web Hosting

## Project Overview

This project demonstrates the creation of a custom Amazon Virtual Private Cloud (VPC) and deployment of a web server using Amazon EC2 and Apache HTTP Server.

The objective is to understand AWS networking fundamentals, subnet configuration, internet connectivity, security groups, and basic cloud-based web hosting.

## Technologies Used

- Amazon Web Services (AWS)
- Amazon VPC
- Amazon EC2
- Amazon Linux 2023
- Internet Gateway
- Route Tables
- Security Groups
- Apache HTTP Server
- HTML and CSS
- Git and GitHub

## AWS Architecture

The project uses a custom VPC with separate public and private subnets.

| Component | Configuration |
|---|---|
| AWS Region | Asia Pacific (Mumbai) |
| VPC CIDR | `10.0.0.0/16` |
| Public Subnet | `10.0.0.0/20` |
| Private Subnet | `10.0.128.0/20` |
| Internet Gateway | Attached to VPC |
| NAT Gateway | Not configured |
| EC2 Operating System | Amazon Linux 2023 |
| Web Server | Apache HTTP Server |

### Network Design

- A public subnet hosts the EC2 web server.
- A private subnet is configured separately for network isolation.
- An Internet Gateway provides internet connectivity to the public subnet through its route table.
- The private subnet has no direct route to the internet.
- Security groups control inbound traffic to the EC2 instance.

## Implementation Steps

1. Created a custom VPC.
2. Enabled DNS resolution and DNS hostnames.
3. Created public and private subnets.
4. Attached an Internet Gateway.
5. Configured the public route table.
6. Configured EC2 security group rules.
7. Launched an Amazon Linux 2023 EC2 instance in the public subnet.
8. Installed and configured Apache HTTP Server.
9. Created a custom HTML webpage.
10. Accessed the deployed website through the EC2 public IPv4 address.

## Website Deployment

The custom webpage is hosted on an Amazon EC2 instance using Apache HTTP Server.

The website displays the project name, AWS deployment information, operating system, and web server status.

## Screenshots

The `screenshots/` directory contains evidence of the AWS implementation:

- VPC dashboard
- VPC resource map
- EC2 instance details
- Apache service status
- Deployed website

## Learning Outcomes

- Understanding AWS VPC networking.
- Creating and configuring subnets.
- Understanding Internet Gateway and route tables.
- Configuring EC2 security groups.
- Launching and accessing an EC2 instance.
- Installing and managing Apache HTTP Server.
- Deploying a static website on AWS.
- Using Git and GitHub for project version control.

## Author

**Sourav Das**

## Project Status

Successfully deployed and tested.