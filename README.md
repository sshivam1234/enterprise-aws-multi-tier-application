# **Enterprise AWS Multi-Tier Application**

## **1. Project Overview**

The Enterprise AWS Multi-Tier Application is a cloud infrastructure project built using Amazon Web Services (AWS).

The project demonstrates how to design and configure a scalable and secure multi-tier architecture using AWS networking, compute, database, storage, load balancing, and monitoring services.

The infrastructure uses a custom VPC with public and private subnets to separate internet-facing resources from application resources.

The project also demonstrates load balancing, Auto Scaling, database connectivity, shared storage, monitoring, logging, and infrastructure troubleshooting.

## **2. Project Objectives**

- Build a custom AWS VPC.
- Configure public and private subnets.
- Implement secure network connectivity.
- Deploy application servers in private subnets.
- Configure an internet-facing Application Load Balancer.
- Implement Auto Scaling.
- Configure Amazon RDS for MySQL.
- Configure EBS, EFS, and S3 storage.
- Implement monitoring and logging using CloudWatch and CloudTrail.
- Configure email notifications using SNS.

## **3. AWS Services Used**

| **Category** | **AWS Services** |
|---|---|
| Networking | VPC, Subnets, Internet Gateway, NAT Gateway, Route Tables |
| Compute | EC2, AMI, Launch Template, Auto Scaling |
| Load Balancing | Application Load Balancer, Target Group |
| Database | Amazon RDS for MySQL |
| Storage | EBS, EFS, S3 |
| Security | IAM, Security Groups, Network ACL |
| Monitoring | CloudWatch, CloudTrail |
| Notifications | Amazon SNS |

## **4. Architecture Overview**

The project uses a multi-tier architecture with public-facing load balancing and private application resources.

The Application Load Balancer receives HTTP traffic and forwards requests to application instances in the private network. The Bastion Host provides an administrative access path to private EC2 instances.

The RDS MySQL database and EFS storage are accessed through their respective Security Group rules.

*Note: The architecture diagram is a logical representation of the project infrastructure and is not a live infrastructure diagram.*

## **5. Network Configuration**

### **5.1 VPC Details**

| **Configuration** | **Value** |
|---|---|
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| VPC CIDR | `10.0.0.0/16` |
| AWS Region | Mumbai (`ap-south-1`) |
| DNS Resolution | Enabled |
| DNS Hostnames | Enabled |

### **5.2 Subnet Configuration**

| **Subnet Name** | **Type** | **CIDR** | **Availability Zone** |
|---|---|---|---|
| Public-Web-1 | Public | `10.0.1.0/24` | ap-south-1a |
| Private-App-1 | Private | `10.0.2.0/24` | ap-south-1a |
| Public-Web-2 | Public | `10.0.4.0/24` | ap-south-1b |
| Private-App-2 | Private | `10.0.5.0/24` | ap-south-1b |

The project uses an Internet Gateway for public subnet connectivity and a Regional NAT Gateway for outbound internet access from private subnets.

## **6. Load Balancing and Auto Scaling**

- Configured an internet-facing Application Load Balancer named `Enterprise-ALB`.
- Deployed the ALB across Public-Web-1 and Public-Web-2.
- Created a target group named `Enterprise-App-TG`.
- Configured an HTTP listener on port 80.
- Configured HTTP health checks using `/`.
- Configured an Auto Scaling Group named `Enterprise-ASG`.
- Created a Launch Template named `Enterprise-App-LT`.

### **6.1 Auto Scaling Configuration**

| **Setting** | **Value** |
|---|---|
| Minimum Capacity | 1 |
| Desired Capacity | 1 |
| Maximum Capacity | 2 |
| Instance Type | `t3.micro` |

**Note:** The configured Auto Scaling Group capacity is 1 minimum, 1 desired, and 2 maximum. Deployment across both Availability Zones is not verified.

## **7. Database and Storage**

- Amazon RDS for MySQL for relational database services.
- Amazon EBS for block-level storage.
- Amazon EFS for shared file storage.
- Amazon S3 for object storage.
- A separate S3 bucket is configured as the CloudTrail log destination.

The RDS MySQL deployment is configured as Single-AZ.

## **8. Security Configuration**

- Created dedicated Security Groups for different infrastructure components.
- Configured SSH access to private application servers through the Bastion Host.
- Allowed HTTP traffic from ALB-SG to Private-App-SG.
- Restricted RDS MySQL access to Private-App-SG.
- Configured NFS access to EFS from Private-App-SG.
- Used IAM roles for EC2 service permissions.
- Enabled IMDSv2 on the documented EC2 instances.
- Configured a Network ACL for the VPC subnets.

## **9. Monitoring and Logging**

- Created a CloudWatch CPU utilization alarm for `Enterprise-App-Server-1` with a threshold greater than 70%.
- Configured an SNS topic named `Enterprise-CloudWatch-Alerts`.
- Confirmed the SNS email subscription.
- Created a multi-region CloudTrail trail named `Enterprise-CloudTrail`.
- Enabled CloudTrail log file validation.
- Configured an S3 bucket as the CloudTrail log destination.

## **10. Troubleshooting**

During project implementation, an Application Load Balancer target health issue was identified.

**Root Cause:** The application Security Group initially allowed HTTP traffic from Bastion-SG instead of ALB-SG.

**Solution:** Updated the inbound HTTP port 80 rule in Private-App-SG to allow traffic from ALB-SG.

**Result:** After the correction, the target group showed 2 healthy targets and 0 unhealthy targets.

## **11. Repository Structure**

```text
enterprise-aws-multi-tier-application/
│
├── architecture/
├── networking/
├── compute/
├── database/
├── load-balancing/
├── autoscaling/
├── storage/
├── security/
├── monitoring/
├── screenshots/
├── testing/
├── troubleshooting/
│
└── README.md
```

## **12. Project Learning Outcomes**

Through this project, I gained practical experience in:

- AWS VPC and subnet configuration.
- Public and private network architecture.
- Internet Gateway and NAT Gateway.
- EC2 instance management.
- Application Load Balancer configuration.
- Auto Scaling and Launch Templates.
- RDS MySQL configuration.
- EBS, EFS, and S3 storage.
- IAM roles and Security Groups.
- CloudWatch monitoring and SNS notifications.
- CloudTrail logging.
- AWS infrastructure troubleshooting.

## **13. Future Improvements**

- Implement Infrastructure as Code using Terraform.
- Configure a CI/CD pipeline.
- Improve IAM policies using least-privilege access.
- Implement automated application deployment.
- Configure additional monitoring and dashboards.
- Review and configure multi-Availability Zone Auto Scaling.
- Evaluate Multi-AZ database deployment for improved availability.

## **14. Conclusion**

This project demonstrates practical knowledge of AWS cloud infrastructure and multi-tier application architecture.

It helped develop hands-on skills in cloud networking, compute, storage, database management, security, monitoring, and troubleshooting.

The project provides a foundation for further learning and practical development in Cloud Computing and DevOps.
