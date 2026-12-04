# AWS VPC Network Architecture

## 1. Overview

This document describes the AWS network architecture implemented for the Secure EC2 Web Hosting project.

The infrastructure uses a custom VPC with public and private subnets. An EC2 instance running Amazon Linux 2023 is deployed in the public subnet and hosts a website using Apache HTTP Server.

## 2. Network Configuration

| Resource | Configuration |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| VPC Name | devops-project-vpc |
| VPC CIDR | 10.0.0.0/16 |
| Public Subnet CIDR | 10.0.0.0/20 |
| Private Subnet CIDR | 10.0.128.0/20 |
| Internet Gateway | Attached |
| NAT Gateway | Not created |

## 3. Network Components

### VPC

A custom VPC named `devops-project-vpc` was created with the IPv4 CIDR block `10.0.0.0/16`.

DNS resolution and DNS hostnames were enabled.

### Public Subnet

- CIDR: `10.0.0.0/20`
- Contains the EC2 web server.
- Uses a route table with a default route to the Internet Gateway.

### Private Subnet

- CIDR: `10.0.128.0/20`
- Created as a separate private network.
- Does not have a direct internet route.
- No EC2 instance was deployed in this subnet.

### Internet Gateway

An Internet Gateway was attached to the custom VPC to provide internet connectivity for resources in the public subnet.

### Route Table

The public route table contains:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

The private subnet does not have a direct default route to the Internet Gateway.

## 4. EC2 Configuration

| Setting | Value |
|---|---|
| Instance Name | devops-web-server |
| Operating System | Amazon Linux 2023 |
| Root Storage | 8 GiB gp3 |
| Web Server | Apache HTTP Server |
| Deployment Location | Public Subnet |

## 5. Security Group Configuration

The EC2 security group controls inbound network access.

| Protocol | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | My IP and EC2 Instance Connect managed prefix list | Secure administration |
| HTTP | 80 | 0.0.0.0/0 | Public website access |

SSH access is restricted rather than opened to all IP addresses.

## 6. Web Server Deployment

Apache HTTP Server was installed using the Amazon Linux package manager.

Commands used:

```bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl enable httpd
sudo systemctl start httpd
sudo systemctl status httpd
```

The website was created at:

```text
/var/www/html/index.html
```

The deployment was tested using:

```bash
curl http://localhost
```

The website was also successfully opened through the EC2 public IPv4 address.

## 7. Architecture Flow

1. A user accesses the website through the EC2 public IPv4 address.
2. HTTP traffic reaches the VPC through the Internet Gateway.
3. The public route table directs internet-bound traffic to the Internet Gateway.
4. The EC2 security group permits HTTP traffic on port 80.
5. Apache HTTP Server processes the request.
6. The deployed HTML webpage is returned to the user.

## 8. Limitations

- The private subnet was created but does not host an EC2 instance.
- A NAT Gateway was not configured.
- HTTPS was not configured.
- The deployment uses a single EC2 web server.

## 9. Conclusion

This project demonstrates the fundamentals of AWS networking and EC2-based web hosting. It provides practical experience with VPC creation, subnet configuration, routing, security groups, Linux server administration, Apache installation, and website deployment.