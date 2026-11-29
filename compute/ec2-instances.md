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

| Configuration | Value |
|---|---|
| AWS Region | `ap-south-1` |
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| Instance Type | `t3.micro` |
| Operating System | Linux/UNIX |

## **3. EC2 Instance Summary**

The project contains manually configured EC2 instances and Auto Scaling Group-managed instances.

| Instance Name | Instance ID | Subnet | Private IP | Public IP |
|---|---|---|---|---|
| Enterprise-Bastion-Host | `i-04dd1f6005e08790c` | Public-Web-1 | `10.0.1.21` | `13.206.239.151` |
| Enterprise-App-Server-1 | `i-09c0262f61a730dab` | Private-App-1 | `10.0.2.249` | Not assigned |
| Auto Scaling Instance | `i-073193e0704841700` | Private-App-1 | `10.0.2.132` | Not assigned |

## **4. Bastion Host Configuration**

A Bastion Host is an EC2 instance deployed in a public subnet. It provides an administrative entry point to access resources in private subnets.

### **Instance Configuration**

| Property | Value |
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

| Property | Value |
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

| Property | Value |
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

| Property | Value |
|---|---|
| Name | Enterprise-App-LT |
| Launch Template ID | `lt-06a52b6c0f23e2c2b` |
| Default Version | 1 |
| Description | Launch template for Enterprise application |
| AMI | `ami-0ac8dbd95de65d8be` |
| Instance Type | `t3.micro` |
| Key Pair | AutoScaling-Key |
| Security Group | Private-App-SG |

### **Purpose**

- Defines the AMI used by Auto Scaling.
- Specifies the EC2 instance type.
- Defines the key pair and Security Group.
- Provides a reusable instance launch configuration.

## **9. Auto Scaling Group Configuration**

Amazon EC2 Auto Scaling automatically manages EC2 instance capacity according to the configured scaling limits and policies.

### **Auto Scaling Group Details**

| Property | Value |
|---|---|
| Name | Enterprise-ASG |
| Desired Capacity | 1 |
| Minimum Capacity | 1 |
| Maximum Capacity | 2 |
| Instance Type | `t3.micro` |
| Launch Template | Enterprise-App-LT |

### **Instance Management**

The Auto Scaling Group uses the `Enterprise-App-LT` Launch Template to launch application instances.

During the captured AWS Console session:

- Instance `i-073193e0704841700` was InService and Healthy.
- Instance `i-0d9e566f0bb784559` was Terminating and Unhealthy.

These are observed instance lifecycle states, not permanent configuration values.

### **Working**

1. The Auto Scaling Group uses the configured Launch Template.
2. It maintains the desired instance capacity.
3. It checks instance health.
4. It can launch replacement instances when required.
5. It can scale capacity within the configured minimum and maximum limits.

## **10. EC2 Security Configuration**

The project uses separate Security Groups for different infrastructure components.

| Instance / Resource | Security Group |
|---|---|
| Bastion Host | Bastion-SG |
| Application Server | Private-App-SG |
| Auto Scaling Application Instances | Private-App-SG |
| Application Load Balancer | ALB-SG |

Security Groups control inbound and outbound traffic according to configured rules.

Refer to `../networking/security-groups.md` for detailed Security Group configurations.

## **11. IAM Role Configuration**

The application server uses the IAM role:

`Enterprise-EC2-S3-Role`

This role provides AWS permissions to the EC2 instance without requiring access keys to be stored directly on the server.

The role was observed with `CloudWatchAgentServerPolicy` and `AmazonS3FullAccess` attached.

**Security consideration:** AmazonS3FullAccess provides broad S3 permissions. In a production environment, replace broad permissions with a least-privilege policy.

## **12. EC2 Monitoring**

EC2 monitoring helps track instance performance and operational health.

The manually configured Bastion Host and application server showed basic monitoring as disabled in their instance details.

The project also includes a CloudWatch CPU utilization alarm for application server monitoring.

Refer to the monitoring documentation for alarm configuration and notification details.

## **13. Troubleshooting Scenarios**

### **Scenario 1: Unable to Connect to Bastion Host**

Possible causes:

- Incorrect public IP address.
- SSH port 22 is not allowed.
- Incorrect private key or username.
- Network connectivity issue.

### **Scenario 2: Unable to Connect to Private EC2**

Possible causes:

- Bastion Host connectivity issue.
- Private-App-SG does not allow SSH from Bastion-SG.
- Incorrect private IP address.
- Incorrect SSH key or username.

### **Scenario 3: Auto Scaling Instance Is Unhealthy**

Possible causes:

- EC2 instance status checks are failing.
- Incorrect Launch Template configuration.
- Application startup failure.
- Insufficient resources.
- Auto Scaling health checks report an unhealthy instance.

### **Scenario 4: Private Instance Cannot Access the Internet**

Possible causes:

- Incorrect private route table.
- NAT Gateway is unavailable.
- Security Group or Network ACL restrictions.
- DNS resolution problem.

## **14. Security Best Practices**

- Deploy application servers in private subnets.
- Restrict SSH access to trusted sources.
- Use IAM roles instead of storing AWS access keys on EC2 instances.
- Require IMDSv2.
- Use custom AMIs for consistent deployments.
- Keep operating systems and applications updated.
- Monitor instance health and performance.
- Apply least-privilege IAM and Security Group policies.

## **15. Limitations and Future Improvements**

Possible improvements include:

- Deploying application instances across both Availability Zones.
- Configuring suitable Auto Scaling policies.
- Enabling detailed EC2 monitoring where required.
- Reviewing IAM permissions.
- Improving application health checks.
- Implementing automated application deployment.

## **16. Conclusion**

Amazon EC2 provides the compute infrastructure for the Enterprise Multi-Tier Application.

The project uses a Bastion Host for administrative access, a private application server for application workloads, and an Auto Scaling Group with a custom AMI and Launch Template for automated instance management.

This architecture demonstrates EC2 provisioning, private network access, reusable machine images, and basic infrastructure scaling.
