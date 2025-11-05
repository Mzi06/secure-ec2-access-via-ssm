# secure-ec2-access-via-ssm
Hands-on AWS project: launched Windows EC2 in a VPC, configured IAM and SSM for secure remote access.

#  AWS VPC Setup with Windows EC2 and SSM Access

## Table of Contents
- [Overview](#overview)
- [Tools & Services Used](#tools--services-used)
- [Architecture Summary](#architecture-summary)
- [Key Setup Steps](#key-setup-steps)
- [Screenshots](#screenshots)
- [Lessons Learned](#lessons-learned)


## Overview
This project documents the setup of a secure AWS Virtual Private Cloud (VPC) with a Windows EC2 instance. It includes IAM role configuration, Systems Manager (SSM) troubleshooting, and secure access using RDP and `.pem` keys. The goal was to enable remote management without relying on SSH, and to build hands-on cloud experience for my portfolio.

---

## Tools & Services Used
- AWS VPC
- EC2 (Windows)
- IAM Roles & Policies
- Systems Manager (SSM)
- PuTTYgen (for key conversion)
- Remote Desktop Protocol (RDP)

---

## Architecture Summary

| Component        | Description                                                                      |
|--------------------|------------------------------------------------------------|
| VPC                      | Default VPC with public subnet                                     |
| Subnet                 | Public subnet for EC2 instance                                       |
| Internet Gateway | Attached to VPC for outbound internet access              |
| Security Group     | Allows RDP (port 3389) and HTTPS (port 443)               |
| IAM Role              | AmazonSSMManagedInstanceCore attached to EC2     |
| EC2 Instance        | Windows Server 2019 with SSM Agent running             |

---

## Key Setup Steps
1. Created a VPC and attached an Internet Gateway.
2. Launched Windows EC2 instance in public subnet.
3. Converted `.ppk` to `.pem` using PuTTYgen for secure access.
4. Created IAM role with `AmazonSSMManagedInstanceCore` policy.
5. Attached IAM role to EC2 instance.
6. Verified SSM Agent status and connected via Systems Manager.
7. Connected via RDP using decrypted password and `.pem` key.

---

## Screenshots

![Image](https://github.com/user-attachments/assets/7222de33-e2d4-4303-8a9d-e1cda6a201f9)

![Image](https://github.com/user-attachments/assets/b278df35-21fc-4133-9781-f4961cf65762)

![Image](https://github.com/user-attachments/assets/ad76e3fa-c492-46e2-9721-eadc2a4cb317)

![Image](https://github.com/user-attachments/assets/4e3d2bb3-c04f-4480-b6ec-ac26cd166e3b)

![Image](https://github.com/user-attachments/assets/f40b7a94-156c-4181-a3cf-c73fa1db962e)

![Image](https://github.com/user-attachments/assets/372090ef-6e43-4b45-9f11-22b44a35d7dd)

![Image](https://github.com/user-attachments/assets/3ef8c100-888a-45cf-a485-58f6c58b1809)

<img width="1318" height="620" alt="Image" src="https://github.com/user-attachments/assets/7e510592-0e77-417a-ab6a-b9ba48df06b3" />

---

## Lessons Learned
- Understood that the Virtual Private Cloud and subnets provide the fundamental layer of network isolation. 
- Successfully configured the Internet Gateway and Route Table to explicitly define the path for public traffic.
- Learned to use the security group as a crucial, instance-level stateful firewall. This demonstrates the ability to manage traffic based on the applications needs. 
- Strictly enforced the Principle of Least Privilege by restricting inbound traffic to only my specific IP address. This practice severely limits exposure to brute-force attacks and is a core security necessity. 
- IAM roles are essential for enabling SSM access.
- SSM Agent must be installed and running for Systems Manager to work.
- Security groups must allow outbound HTTPS for SSM connectivity.
- Understood that using EC2 Key Pairs for SSH is vastly more secure than traditional passwords.

---

## Let's Connect! 
- [LinkedIn](https://www.linkedin.com/in/mzimasi-sibande)
- [GitHub](https://github.com/Mzi06)

---
