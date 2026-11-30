# **Amazon EC2 Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon Elastic Compute Cloud (EC2) provides scalable virtual servers in AWS.

In this project, EC2 instances are used to host application workloads and provide secure administrative access to private infrastructure.

The project uses:

- Bastion Host
- Private Application Server
- Custom Amazon Machine Image (AMI)
- Launch Template
- Auto Scaling Group

## **2. AWS Environment Details**

| **Configuration** | **Value** |
|---|---|
| AWS Region | `ap-south-1` |
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| Instance Type | `t3.micro` |
| Operating System | Linux/UNIX |

## **3. EC2 Instance Summary**

The project contains manually configured EC2 instances and Auto Scaling Group-managed instances.

| **Instance Name** | **Instance ID** | **Subnet** | **Private IP** | **Public IP** |
|---|---|---|---|---|
| Enterprise-Bastion-Host | `i-04dd1f6005e08790c` | Public-Web-1 | `10.0.1.21` | `13.206.239.151` |
| Enterprise-App-Server-1 | `i-09c0262f61a730dab` | Private-App-1 | `10.0.2.249` | Not assigned |
| Auto Scaling Instance | `i-073193e0704841700` | Private-App-1 | `10.0.2.132` | Not assigned |

## **4. Bastion Host Configuration**

A Bastion Host is an EC2 instance deployed in a public subnet. It provides an administrative entry point to access resources in private subnets.

### **Instance Configuration**

| **Property** | **Value** |
|---|---|
| Instance Name | Enterprise-Bastion-Host |
| Instance ID | `i-04dd1f6005e08790c` |
| Instance Type | `t3.micro` |
| Instance State | Running |
| VPC | Enterprise-VPC |
| Subnet | Public-Web-1 |
| Availability Zone | `ap-south-1a` |
| Private IP | `10.0.1.21` |
| Public IP | `13.206.239.151` |
| Security Group | Bastion-SG |
| IAM Role | None |
| IMDSv2 | Required |

### **Purpose**

- Provides administrative access to private EC2 instances.
- Acts as a controlled entry point into the private network.
- Uses SSH for remote administration.
- Restricts inbound access through the configured public IP.

## **5. Private Application Server Configuration**

The application server is deployed inside a private subnet to avoid direct public internet exposure.

### **Instance Configuration**

| **Property** | **Value** |
|---|---|
| Instance Name | Enterprise-App-Server-1 |
| Instance ID | `i-09c0262f61a730dab` |
| Instance Type | `t3.micro` |
| Instance State | Running |
| VPC | Enterprise-VPC |
| Subnet | Private-App-1 |
| Availability Zone | `ap-south-1a` |
| Private IP | `10.0.2.249` |
| Public IP | Not assigned |
| Security Group | Private-App-SG |
| IAM Role | Enterprise-EC2-S3-Role |
| Operating System | Linux/UNIX |
| IMDSv2 | Required |

### **Purpose**

- Hosts application workloads.
- Runs inside a private subnet.
- Receives administrative access through the configured Bastion Host security group permissions.
- Uses an IAM role for AWS service access.
- Can use EFS for shared storage when configured.

## **6. Bastion Host Connectivity**

The Bastion Host provides a controlled SSH access path to the private application server.

### **Connection Flow**

Administrator → Bastion Host → Private Application Server

### **SSH Commands**

Connect to the Bastion Host:

```bash
ssh -i bastion-key.pem ec2-user@BASTION_PUBLIC_IP
```

Connect from the Bastion Host to the private instance:

```bash
ssh -i application-key.pem ec2-user@10.0.2.249
```

**Note:** Replace the example key filenames and username with the actual key and operating system username. The commands assume the required private key is securely available on the Bastion Host.

## **7. Custom Amazon Machine Image (AMI)**

An Amazon Machine Image provides the information required to launch an EC2 instance.

In this project, a custom AMI named `Enterprise-App-AMIx` is used by the Auto Scaling Launch Template.

### **AMI Configuration**

| **Property** | **Value** |
|---|---|
| AMI Name | Enterprise-App-AMIx |
| AMI ID | `ami-0ac8dbd95de65d8be` |
| Source AMI ID | `ami-0593d733c2fc5bd2e` |
| Status | Available |
| Platform | Linux/UNIX |
| Architecture | x86_64 |
| Root Device Type | EBS |
| Root Device Name | `/dev/xvda` |
| Source AMI Region | `ap-south-1` |

### **Purpose**

- Provides a reusable machine image for application instances.
- Allows the Auto Scaling Group to launch instances using a consistent AMI.
- Helps maintain a common application server baseline.

## **8. Launch Template Configuration**

A Launch Template defines the configuration used to launch EC2 instances.

### **Launch Template Details**

| **Property** | **Value** |
|---|---|
| Name | Enterprise-App-LT |
| Launch
