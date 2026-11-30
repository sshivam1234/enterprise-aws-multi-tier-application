# **Deployment Guide – Enterprise AWS Multi-Tier Application**

## **1. Introduction**

This document explains the deployment process and configuration of the Enterprise AWS Multi-Tier Application using Amazon Web Services (AWS).

The project uses AWS networking, compute, database, storage, load balancing, security, and monitoring services to build a multi-tier cloud infrastructure.

The deployment guide documents the resources configured during the project implementation.

## **2. AWS Region**

| **Configuration** | **Value** |
|---|---|
| AWS Cloud Provider | Amazon Web Services |
| AWS Region | Mumbai |
| Region Code | `ap-south-1` |

## **3. Prerequisites**

Before configuring the infrastructure, the following requirements should be available:

- An active AWS account.
- Access to the AWS Management Console.
- Basic knowledge of AWS services.
- Basic Linux command-line knowledge.
- An SSH key pair for EC2 access.
- Basic understanding of VPC, subnetting, and networking.
- Required permissions to create and manage AWS resources.

## **4. Deployment Architecture**

The project follows a multi-tier architecture consisting of:

1. Networking Layer
2. Compute Layer
3. Load Balancing Layer
4. Database Layer
5. Storage Layer
6. Security Layer
7. Monitoring and Logging Layer

The Application Load Balancer receives incoming HTTP requests and forwards them to application instances in the private network.

The Bastion Host provides administrative SSH access to private EC2 instances.

## **5. VPC and Network Configuration**

### **5.1 Create a Custom VPC**

A custom VPC named `Enterprise-VPC` was configured.

| **Configuration** | **Value** |
|---|---|
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| IPv4 CIDR | `10.0.0.0/16` |
| Region | `ap-south-1` |
| DNS Resolution | Enabled |
| DNS Hostnames | Enabled |

### **5.2 Create Subnets**

Four project subnets were configured across two Availability Zones.

| **Subnet Name** | **Type** | **CIDR** | **Availability Zone** |
|---|---|---|---|
| Public-Web-1 | Public | `10.0.1.0/24` | ap-south-1a |
| Private-App-1 | Private | `10.0.2.0/24` | ap-south-1a |
| Public-Web-2 | Public | `10.0.4.0/24` | ap-south-1b |
| Private-App-2 | Private | `10.0.5.0/24` | ap-south-1b |

### **5.3 Configure Internet Gateway**

An Internet Gateway was configured to provide internet connectivity to resources using the public route table.

The public route table contains the following default route:

| **Destination** | **Target** |
|---|---|
| `0.0.0.0/0` | Internet Gateway |

### **5.4 Configure NAT Gateway**

A Regional NAT Gateway named `Enterprise-NAT-GW` was configured.

| **Configuration** | **Value** |
|---|---|
| Name | Enterprise-NAT-GW |
| NAT Gateway ID | `nat-1a2127fddc817f2c2` |
| Connectivity Type | Public |
| Status | Available |

The private route table uses the NAT Gateway for outbound internet connectivity.

### **5.5 Configure Route Tables**

Two custom route tables were configured for public and private subnet routing.

**Public Route Table**

| **Destination** | **Target** |
|---|---|
| `10.0.0.0/16` | Local |
| `0.0.0.0/0` | Internet Gateway |

**Private Route Table**

| **Destination** | **Target** |
|---|---|
| `10.0.0.0/16` | Local |
| `0.0.0.0/0` | Regional NAT Gateway |

## **6. Security Group Configuration**

Five Security Groups were configured to control network communication between AWS resources.

| **Security Group** | **Purpose** |
|---|---|
| ALB-SG | Controls Application Load Balancer traffic |
| Private-App-SG | Controls private application server access |
| Bastion-SG | Controls Bastion Host access |
| RDS-MySQL-SG | Controls database connectivity |
| EFS-SG | Controls EFS network access |

### **6.1 Important Inbound Rules**

| **Security Group** | **Port** | **Source** | **Purpose** |
|---|---|---|---|
| ALB-SG | 80 | `0.0.0.0/0` | HTTP traffic |
| Bastion-SG | 22 | My IP (/32) | SSH access |
| Private-App-SG | 22 | Bastion-SG | Administrative SSH |
| Private-App-SG | 80 | ALB-SG | Application HTTP |
| RDS-MySQL-SG | 3306 | Private-App-SG | MySQL connection |
| EFS-SG | 2049 | Private-App-SG | NFS connection |

## **7. Bastion Host Deployment**

An EC2 instance named `Enterprise-Bastion-Host` was deployed in the public subnet.

| **Configuration** | **Value** |
|---|---|
| Instance Name | Enterprise-Bastion-Host |
| Instance ID | `i-04dd1f6005e08790c` |
| Instance Type | `t3.micro` |
| Subnet | Public-Web-1 |
| Private IP | `10.0.1.21` |
| Security Group | Bastion-SG |
| Status | Running |

The Bastion Host provides an administrative SSH entry point to private application instances.

### **7.1 Connect to Bastion Host**

Example SSH command:

```bash
ssh -i /path/to/key.pem USERNAME@BASTION_PUBLIC_IP
```

Replace the key path, username, and public IP with the correct instance details.

## **8. Private EC2 Deployment**

An application EC2 instance named `Enterprise-App-Server-1` was deployed in the private subnet.

| **Configuration** | **Value** |
|---|---|
| Instance Name | Enterprise-App-Server-1 |
| Instance ID | `i-09c0262f61a730dab` |
| Instance Type | `t3.micro` |
| Private IP | `10.0.2.249` |
| Subnet | Private-App-1 |
| Security Group | Private-App-SG |
| Public IP | Not assigned |
| Status | Running |

### **8.1 Connect to Private EC2**

After connecting to the Bastion Host, connect to the private application server.

```bash
ssh USERNAME@10.0.2.249
```

The SSH key must be made available securely to the second connection, for example through SSH agent forwarding.

Do not unnecessarily copy private SSH keys onto the Bastion Host.

## **9. Application Load Balancer Configuration**

An internet-facing Application Load Balancer named `Enterprise-ALB` was configured.

| **Configuration** | **Value** |
|---|---|
| Name | Enterprise-ALB |
| Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | Enterprise-VPC |
| Listener | HTTP |
| Listener Port | 80 |
| Status | Active |

The ALB is deployed across:

- Public-Web-1 (`ap-south-1a`)
- Public-Web-2 (`ap-south-1b`)

### **9.1 Target Group Configuration**

| **Configuration** | **Value** |
|---|---|
| Target Group | Enterprise-App-TG |
| Target Type | Instance |
| Protocol | HTTP |
| Port | 80 |
| Health Check Path | `/` |
| Success Code | 200 |

The target group was observed with 2 healthy targets and 0 unhealthy targets after correcting the application Security Group rule.

## **10. Auto Scaling Configuration**

An Auto Scaling Group named `Enterprise-ASG` was configured.

| **Configuration** | **Value** |
|---|---|
| Auto Scaling Group | Enterprise-ASG |
| Launch Template | Enterprise-App-LT |
| Instance Type | `t3.micro` |
| Minimum Capacity | 1 |
| Desired Capacity | 1 |
| Maximum Capacity | 2 |

The Launch Template contains the application AMI, instance type, key pair, and Private-App-SG.

**Note:** Multi-AZ placement of the Auto Scaling Group has not been verified. The configured capacity does not by itself confirm that instances will launch across both Availability Zones.

## **11. Amazon RDS MySQL Configuration**

An Amazon RDS MySQL database was configured for the application.

| **Configuration** | **Value** |
|---|---|
| DB Instance Identifier | database-1 |
| Database Engine | MySQL |
| Engine Version | 8.4.11 |
| Instance Class | db.t4g.micro |
| Storage | 20 GiB |
| Storage Type | gp2 |
| Database Name | enterprise_db |
| Port | 3306 |
| Deployment | Single-AZ |
| Public Access | Disabled |
| Encryption | Enabled |

The database is deployed in the private network and uses `RDS-MySQL-SG` for network access control.

The application EC2-to-RDS MySQL connection was tested successfully.

## **12. Storage Configuration**

### **12.1 Amazon EBS**

Amazon EBS was configured as block-level storage for EC2.

The attached volume was formatted with XFS and mounted at:

`/data`

The UUID was configured in `/etc/fstab` for persistent mounting.

### **12.2 Amazon EFS**

An Amazon EFS file system was configured for shared file storage.

The EFS file system was mounted at:

`/mnt/efs`

The `amazon-efs-utils` package was installed, and TLS was used for mounting.

EFS network access is controlled through EFS-SG using NFS TCP port 2049.

### **12.3 Amazon S3**

An S3 bucket was created for application files and backup storage.

| **Configuration** | **Value** |
|---|---|
| Bucket Name | enterprise-app-backup-bucket |
| Region | ap-south-1 |
| Block Public Access | Enabled |

A separate S3 bucket is configured as the CloudTrail log destination.

S3 versioning, lifecycle configuration, and application backup automation have not been verified.

## **13. IAM Configuration**

An IAM role named `Enterprise-EC2-S3-Role` was created and attached to `Enterprise-App-Server-1`.

| **Configuration** | **Value** |
|---|---|
| IAM Role | Enterprise-EC2-S3-Role |
| Attached Instance | Enterprise-App-Server-1 |
| Policy | AmazonS3FullAccess |
| Policy | CloudWatchAgentServerPolicy |

**Security Note:** AmazonS3FullAccess provides broad S3 permissions. A least-privilege policy should be considered for production use.

The IAM role attachment to Auto Scaling instances has not been verified.

## **14. Monitoring and Logging Configuration**

### **14.1 Amazon CloudWatch**

A CloudWatch CPU utilization alarm was configured.

| **Configuration** | **Value** |
|---|---|
| Alarm Name | Enterprise-App-Server-1-High-CPU |
| Metric | CPUUtilization |
| Namespace | AWS/EC2 |
| Statistic | Average |
| Threshold | Greater than 70% |
| Period | 5 minutes |
| Evaluation | 1 out of 1 |

### **14.2 Amazon SNS**

An SNS topic was configured for CloudWatch alarm notifications.

| **Configuration** | **Value** |
|---|---|
| Topic Name | Enterprise-CloudWatch-Alerts |
| Topic Type | Standard |
| Subscription Type | Email |
| Subscription Status | Confirmed |

The email subscription endpoint is intentionally not included in this documentation.

### **14.3 AWS CloudTrail**

A multi-region CloudTrail trail was configured.

| **Configuration** | **Value** |
|---|---|
| Trail Name | Enterprise-CloudTrail |
| Logging Status | Enabled |
| Multi-Region Trail | Yes |
| Log File Validation | Enabled |
| S3 Destination | Configured |

CloudTrail delivers logs to the configured S3 destination bucket.

## **15. Network Access and Connectivity Testing**

The following connectivity checks were performed or documented during project implementation.

| **Test** | **Expected Result** | **Status** |
|---|---|---|
| Bastion Host SSH access | Successful connection | Configured |
| Private EC2 SSH access | Connection through Bastion Host | Configured |
| Application HTTP response | HTTP 200 OK locally | Tested |
| ALB target health | 2 healthy targets | Tested |
| EC2-to-RDS connection | Successful MySQL connection | Tested |
| EFS mount | Mounted at `/mnt/efs` | Configured |
| S3 application access | Successful access | Not verified |
| Auto Scaling scale-out | New instance launches | Not verified |

**Note:** Configured means the resource or setting exists. It does not mean every possible end-to-end test has been performed.

## **16. Troubleshooting**

### **16.1 ALB Target Health Issue**

**Problem:** Application targets were showing unhealthy status.

**Root Cause:** Private-App-SG initially allowed HTTP traffic from Bastion-SG instead of ALB-SG.

**Solution:** Updated the inbound HTTP port 80 rule to allow traffic from ALB-SG.

**Result:** The target group subsequently showed 2 healthy targets and 0 unhealthy targets.

### **16.2 Private EC2 Connection Issue**

Possible causes:

- Incorrect SSH key or username.
- SSH port 22 not allowed from Bastion-SG.
- Incorrect private IP address.
- Network routing issue.

### **16.3 RDS Connection Issue**

Possible causes:

- MySQL port 3306 not allowed.
- Incorrect database endpoint.
- Incorrect database credentials.
- Security Group or routing issue.

### **16.4 EFS Mount Issue**

Possible causes:

- NFS port 2049 not allowed.
- Incorrect EFS mount command.
- Missing EFS mount target.
- Network connectivity issue.

## **17. Security Best Practices**

- Use private subnets for application and database resources.
- Restrict SSH access to trusted administrator IP addresses.
- Use Security Group references for internal communication.
- Avoid exposing database instances to the public internet.
- Follow the principle of least privilege for IAM policies.
- Review inbound and outbound Security Group rules.
- Use secure SSH key management.
- Monitor infrastructure using CloudWatch.
- Maintain CloudTrail logs for auditing.
- Avoid storing credentials or private keys in GitHub.

## **18. Future Improvements**

- Implement Infrastructure as Code using Terraform.
- Configure CI/CD using Jenkins or another pipeline tool.
- Implement automated application deployment.
- Configure Auto Scaling across multiple Availability Zones.
- Evaluate Multi-AZ RDS deployment.
- Configure more CloudWatch dashboards and alarms.
- Implement least-privilege IAM policies.
- Automate application backups to Amazon S3.

## **19. Conclusion**

The Enterprise AWS Multi-Tier Application demonstrates practical implementation of AWS cloud infrastructure.

The project covers VPC networking, EC2 instances, Bastion Host access, Application Load Balancing, Auto Scaling, RDS MySQL, EBS, EFS, S3, IAM, CloudWatch, SNS, and CloudTrail.

It provides practical experience in cloud infrastructure deployment, network security, monitoring, troubleshooting, and DevOps fundamentals.
