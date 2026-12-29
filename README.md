# aws-secure-vpc-bastion-architecture
Production-grade 2-Tier AWS VPC Architecture with Bastion Host, Private Subnet Web Server, NAT Gateway, and Bash Automation.
# AWS Secure 2-Tier VPC Architecture with Bastion Host & NAT Gateway

A production-grade, secure 2-tier AWS network architecture featuring public and private subnets, an Internet Gateway, a NAT Gateway for outbound private internet access, strict Security Group chaining, and secure administrative access via a Bastion Host and SSH Tunneling.

## Architecture Diagram

![Architecture Diagram](architecture.jpg.jpg)

## Architecture Overview

- **VPC:** `my-secure-vpc` (`10.0.0.0/16`) in `ap-south-2` (Hyderabad)
- **Public Subnet:** `10.0.1.0/24` (Hosts the Bastion Host & NAT Gateway, routed via Internet Gateway)
- **Private Subnet:** `10.0.2.0/24` (Hosts the isolated Nginx Web Server with no public IP, routed via NAT Gateway for outbound updates)
- **Security Groups:**
  - **Bastion-SG:** Allows inbound SSH (Port 22) strictly from authorized IP.
  - **Private-Web-SG:** Allows inbound SSH (Port 22) and HTTP (Port 80) **exclusively** from `Bastion-SG`.

## VPC Resource Map

![VPC Resource Map](Screenshot%202026-12-30%20022631.png)

## Implementation Steps

1. **VPC & Subnets:** Created a custom VPC (`10.0.0.0/16`) with isolated Public (`10.0.1.0/24`) and Private (`10.0.2.0/24`) subnets.
2. **Routing & Gateways:**
   - Attached an **Internet Gateway (IGW)** and configured the Public Route Table (`0.0.0.0/0 -> IGW`).
   - Deployed a **NAT Gateway** with an Elastic IP in the Public Subnet and configured the Private Route Table (`0.0.0.0/0 -> NAT Gateway`).
3. **Security Group Chaining:** Configured `Private-Web-SG` to accept traffic only from `Bastion-SG` rather than CIDR blocks.
4. **EC2 Deployment & Web Server Setup:**
   - Launched `bastion-host` in the Public Subnet and `private-web-server` in the Private Subnet.
   - Connected to the private instance via the Bastion Host, installed **Nginx** through the NAT Gateway, and deployed a custom status page.

## Verification via SSH Port Forwarding (Tunneling)

Accessed the private web server (`10.0.2.147`) securely from a local browser without exposing Port 80 to the public internet:

```bash
ssh -i my-vpc-key.pem -L 8080:10.0.2.147:80 ec2-user@<BASTION-PUBLIC-IP>
```

### Final Output (`http://localhost:8080`)

![Private Web Server Output](Screenshot%202026-12-30%20023536.png)
