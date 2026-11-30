# **Architecture Design Decisions**

## **1. Introduction**

This document explains the major architecture design decisions made during the development of the Enterprise AWS Multi-Tier Application.

The purpose is to understand why specific AWS services and configurations were selected for the project.

## **2. Custom VPC Selection**

### **Decision**

Created a custom VPC named `Enterprise-VPC` with CIDR `10.0.0.0/16`.

### **Reason**

- Provides an isolated network environment.
- Allows control over IP address ranges.
- Supports custom subnet and routing configurations.
- Helps organize AWS resources within a dedicated network.

## **3. Public and Private Subnet Separation**

### **Decision**

Created separate public and private subnets across two Availability Zones.

### **Reason**

- Public subnets support internet-facing resources.
- Private subnets host application resources without requiring public IP addresses.
- Separates external access from internal application infrastructure.
- Provides a foundation for multi-AZ network design.

## **4. Internet Gateway Selection**

### **Decision**

Configured an Internet Gateway for the VPC.

### **Reason**

- Provides internet connectivity to resources in public subnets.
- Allows internet-facing services such as the Application Load Balancer to receive external requests.
- Supports communication between the VPC and the internet when routing and security rules permit it.

## **5. Regional NAT Gateway Selection**

### **Decision**

Configured a Regional NAT Gateway named `Enterprise-NAT-GW`.

### **Reason**

- Allows private resources to initiate outbound internet connections.
- Prevents private application instances from requiring public IP addresses for outbound access.
- Supports software updates and access to external repositories.
- Provides managed NAT connectivity through AWS.

## **6. Bastion Host Selection**

### **Decision**

Created a Bastion Host in the public subnet.

### **Reason**

- Provides a controlled entry point for SSH access to private EC2 instances.
- Avoids exposing private application instances directly to the internet.
- Helps centralize administrative access.

## **7. Application Load Balancer Selection**

### **Decision**

Configured an internet-facing Application Load Balancer named `Enterprise-ALB`.

### **Reason**

- Receives incoming HTTP requests from internet users.
- Distributes requests to registered application targets.
- Performs health checks on application instances.
- Helps prevent traffic from being sent to unhealthy targets.

## **8. Auto Scaling Selection**

### **Decision**

Created an Auto Scaling Group named `Enterprise-ASG`.

### **Configuration**

| Setting | Value |
|---|---|
| Minimum Capacity | 1 |
| Desired Capacity | 1 |
| Maximum Capacity | 2 |
| Instance Type | t3.micro |

### **Reason**

- Manages application instance capacity.
- Can launch replacement instances when configured conditions require it.
- Supports scaling within configured minimum and maximum limits.
- Works with Launch Templates to maintain consistent instance configuration.

## **9. Launch Template and AMI Selection**

### **Decision**

Created `Enterprise-App-LT` using the custom AMI `Enterprise-App-AMIx`.

### **Reason**

- Provides a reusable EC2 launch configuration.
- Helps maintain consistent instance settings.
- Allows Auto Scaling to launch instances using the defined AMI and instance configuration.

## **10. Amazon RDS for MySQL Selection**

### **Decision**

Selected Amazon RDS for MySQL as the relational database service.

### **Reason**

- Provides a managed relational database.
- Reduces the need to manually manage database infrastructure.
- Supports structured data storage.
- Allows application servers to connect through private network access and security group rules.

## **11. Storage Services Selection**

### **Amazon EBS**

**Decision:** Used EBS as block-level storage for EC2 instances.

**Reason:**
- Provides persistent block storage.
- Supports operating system and application storage requirements.

### **Amazon EFS**

**Decision:** Configured EFS for shared file storage.

**Reason:**
- Provides a shared file system.
- Can be accessed by multiple supported compute resources.
- Supports shared application data requirements.

### **Amazon S3**

**Decision:** Created S3 buckets for object storage and CloudTrail log storage.

**Reason:**
- Provides scalable object storage.
- Supports storage of files and backup-related data.
- Provides a destination for CloudTrail log files.

## **12. Security Design Decisions**

### **Security Groups**

Separate Security Groups were created for the ALB, application servers, Bastion Host, RDS, and EFS.

**Reason:**
- Controls inbound and outbound traffic.
- Restricts communication between infrastructure components.
- Supports access based on required ports and sources.

### **IAM Roles**

Created `Enterprise-EC2-S3-Role` for EC2 service permissions.

**Reason:**
- Provides AWS permissions through an attached instance role.
- Avoids storing long-term access keys directly on the EC2 instance.
- Supports access to configured AWS services.

### **Network ACL**

Used the VPC's default Network ACL.

**Reason:**
- Provides subnet-level network traffic filtering.
- Works alongside Security Groups as another network security layer.

## **13. Monitoring and Logging Decisions**

### **Amazon CloudWatch**

Configured a CPU utilization alarm with a threshold greater than 70%.

**Reason:**
- Helps monitor EC2 CPU utilization.
- Identifies high CPU conditions.
- Supports alarm-based notifications.

### **Amazon SNS**

Configured an email subscription for the CloudWatch alarm topic.

**Reason:**
- Sends notifications when configured alarm transitions occur.
- Helps administrators become aware of infrastructure conditions.

### **AWS CloudTrail**

Created a multi-region CloudTrail trail with log file validation enabled.

**Reason:**
- Records AWS account activity.
- Supports auditing and investigation.
- Delivers log files to the configured S3 destination.

## **14. Design Limitations and Future Improvements**

The following improvements can be considered in future versions:

- Configure and verify Auto Scaling across both Availability Zones.
- Implement least-privilege IAM policies instead of broad permissions.
- Configure HTTPS using an SSL/TLS certificate.
- Implement Infrastructure as Code using Terraform.
- Develop an automated CI/CD pipeline.
- Configure additional CloudWatch dashboards and application-level monitoring.
- Review backup, recovery, and disaster recovery strategies.

## **15. Conclusion**

The architecture design decisions were made to organize AWS resources into separate layers and provide controlled network access, application traffic distribution, managed database services, storage, security, and monitoring.

This project helped develop practical understanding of AWS architecture design and the reasons behind selecting different cloud services.
