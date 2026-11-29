# **AWS Bastion Host Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

A Bastion Host is an EC2 instance deployed in a public subnet that provides a controlled entry point for accessing resources in private subnets.

In this project, an EC2 instance named `Enterprise-Bastion-Host` is configured as the Bastion Host.

It allows administrative access to private application instances without requiring them to have public IP addresses.

## **2. Bastion Host Configuration**

| Property | Value |
|---|---|
| Instance Name | Enterprise-Bastion-Host |
| Instance ID | `i-04dd1f6005e08790c` |
| Instance Type | `t3.micro` |
| Instance State | Running |
| AWS Region | `ap-south-1` |
| VPC | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| Subnet | Public-Web-1 |
| Availability Zone | `ap-south-1a` |
| Private IP | `10.0.1.21` |
| Public IP | `13.206.239.151` |
| Security Group | Bastion-SG |
| IAM Role | None |
| IMDSv2 | Required |

## **3. Network Configuration**

The Bastion Host is deployed in the public subnet.

| Configuration | Value |
|---|---|
| Subnet Name | Public-Web-1 |
| Subnet CIDR | `10.0.1.0/24` |
| Route Table | Custom-Enterprise-Public-Web-RT |
| Default Route | `0.0.0.0/0` |
| Route Target | Internet Gateway |

The public route table allows internet routing through the Internet Gateway.

## **4. Security Group Configuration**

The Bastion Host uses the Security Group `Bastion-SG`.

**Security Group ID:** `sg-0f56bc7e91516459a3`

### **Inbound Rules**

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP (`58.84.61.28/32`) |
| Custom TCP | TCP | 8080 | My IP (`58.84.61.28/32`) |
| HTTP | TCP | 80 | My IP (`58.84.61.28/32`) |

### **Outbound Rules**

| Type | Protocol | Port | Destination |
|---|---|---|---|
| All traffic | All | All | `0.0.0.0/0` |

## **5. Purpose of Bastion Host**

The Bastion Host provides an administrative access point for private infrastructure.

Its main purposes are:

- Provides SSH access to the private application server.
- Avoids assigning public IP addresses to private application instances.
- Restricts administrative access using a specific public IP.
- Provides a controlled entry point into the VPC.

## **6. SSH Connectivity**

The administrator first connects to the Bastion Host using its public IP.

### **Step 1: Connect to Bastion Host**

```bash
ssh -i bastion-key.pem ec2-user@13.206.239.151
```

### **Step 2: Connect to Private Application Server**

After connecting to the Bastion Host, connect to the private application server:

```bash
ssh -i application-key.pem ec2-user@10.0.2.249
```

**Note:** These are example commands. Replace the key filenames and username with the actual configured values. The required private key must be securely available to the SSH client on the Bastion Host.

## **7. Private Application Server Access**

The private application server uses:

| Property | Value |
|---|---|
| Instance Name | Enterprise-App-Server-1 |
| Private IP | `10.0.2.249` |
| Subnet | Private-App-1 |
| Security Group | Private-App-SG |

The `Private-App-SG` inbound rules allow SSH (TCP 22) and HTTP (TCP 80) from `Bastion-SG`.

This permits the configured Bastion Host security group to initiate the allowed connections.

## **8. Bastion Host Traffic Flow**

The administrative connection follows this path:

Administrator → Internet → Internet Gateway → Bastion Host → Private Application Server

The Bastion Host acts as the intermediate entry point for SSH access to private application resources.

## **9. Troubleshooting Scenarios**

### **Scenario 1: Unable to Connect to Bastion Host**

Possible causes:

- Incorrect public IP address.
- SSH port 22 is not allowed.
- Administrator's public IP has changed.
- Incorrect SSH key or username.
- Internet Gateway or route table configuration issue.

### **Scenario 2: Unable to Connect to Private EC2
