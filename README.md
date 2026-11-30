# **Enterprise AWS Multi-Tier Application**

## **Project Overview**

The Enterprise AWS Multi-Tier Application is a cloud infrastructure project built using Amazon Web Services (AWS).

The project demonstrates how to design and configure a scalable, secure, and highly available multi-tier architecture using AWS networking, compute, database, storage, load balancing, and monitoring services.

The infrastructure uses a custom VPC with public and private subnets to separate internet-facing resources from application resources.

## **Project Objectives**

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

## **AWS Services Used**

| Category | AWS Services |
|---|---|
| Networking | VPC, Subnets, Internet Gateway, NAT Gateway, Route Tables |
| Compute | EC2, AMI, Launch Template, Auto Scaling |
| Load Balancing | Application Load Balancer, Target Group |
| Database | Amazon RDS for MySQL |
| Storage | EBS, EFS, S3 |
| Security | IAM, Security Groups, Network ACL |
| Monitoring | CloudWatch, CloudTrail |
| Notifications | Amazon SNS |

## **Architecture Overview**

The project uses a multi-tier architecture with public-facing load balancing and private application resources.

```mermaid
flowchart TD
    U["Internet Users"] --> ALB["Application Load Balancer"]
    ALB --> TG["Target Group"]
    TG --> APP1["Private App Server 1"]
    TG --> APP2["Private App Server 2"]

    B["Bastion Host"] --> APP1

    APP1 --> RDS["Amazon RDS MySQL"]
    APP2 --> RDS

    APP1 --> EFS["Amazon EFS"]
    APP2 --> EFS

    APP1 --> S3["Amazon S3"]
    APP2 --> S3

    APP1 --> CW["Amazon CloudWatch"]
    APP2 --> CW
    CW --> SNS["Amazon SNS"]

    CT["AWS CloudTrail"] --> LOG["S3 Log Bucket"]
```

*Note: This is a logical architecture diagram. It represents the intended service relationships and is not a live infrastructure diagram.*

## **Network Configuration**

**VPC Details**

| Configuration | Value |
|---|---|
| VPC Name | Enterprise-VPC |
| VPC CIDR | `10.0.0.0/16` |
| AWS Region | Mumbai (`ap-south-1`) |
| DNS Resolution | Enabled |
| DNS Hostnames | Enabled |

**Subnet Configuration**

| Subnet Name | Type | CIDR | Availability Zone |
|---|---|---|---|
| Public-Web-1 | Public | `10.0.1.0/24` | ap-south-1a |
| Private-App-1 | Private | `10.0.2.0/24` | ap-south-1a |
| Public-Web-2 | Public | `10.0.4.0/24` | ap-south-1b |
| Private-App-2 | Private | `10.0.5.0/24` | ap-south-1b |

## **Load Balancing and Auto Scaling**

- Configured an internet-facing Application Load Balancer named `Enterprise-ALB`.
- Created a target group named `Enterprise-App-TG`.
- Configured HTTP listener on port 80.
- Configured HTTP health checks using `/`.
- Configured an Auto Scaling Group named `Enterprise-ASG`.
- Created a Launch Template named `Enterprise-App-LT`.

**Auto Scaling Configuration**

| Setting | Value |
|---|---|
| Minimum Capacity | 1 |
| Desired Capacity | 1 |
| Maximum Capacity | 2 |
| Instance Type | t3.micro |

## **Database and Storage**

- Amazon RDS for MySQL for relational database services.
- Amazon EBS for block-level storage.
- Amazon EFS for shared file storage.
- Amazon S3 for object storage and CloudTrail logs.

## **Security Configuration**

- Created dedicated Security Groups for different infrastructure components.
- Configured SSH access to private application servers through the Bastion Host.
- Allowed HTTP traffic from ALB-SG to Private-App-SG.
- Restricted RDS MySQL access to Private-App-SG.
- Configured NFS access to EFS from Private-App-SG.
- Used IAM roles for EC2 service permissions.
- Enabled IMDSv2 on the documented EC2 instances.

## **Monitoring and Logging**

- Created a CloudWatch CPU utilization alarm with a threshold greater than 70%.
- Configured SNS email notifications.
- Created a multi-region CloudTrail trail.
- Enabled CloudTrail log file validation.
- Configured an S3 bucket as the CloudTrail log destination.

## **Troubleshooting**

During the project implementation, an Application Load Balancer target health issue was identified.

**Root Cause:** The application security group initially allowed HTTP traffic from Bastion-SG instead of ALB-SG.

**Solution:** Updated the inbound HTTP port 80 rule to allow traffic from ALB-SG.

**Result:** The target group subsequently showed 2 healthy targets and 0 unhealthy targets.

## **Repository Structure**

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

## **Project Learning Outcomes**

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

## **Future Improvements**

- Implement Infrastructure as Code using Terraform.
- Configure a CI/CD pipeline.
- Improve IAM policies using least-privilege access.
- Implement automated application deployment.
- Configure additional monitoring and dashboards.
- Review multi-Availability Zone Auto Scaling configuration.

## **Conclusion**

This project demonstrates practical knowledge of AWS cloud infrastructure and multi-tier application architecture.

It helped develop hands-on skills in cloud networking, compute, storage, database management, security, monitoring, and troubleshooting.

The project provides a foundation for further learning and practical development in Cloud Computing and DevOps.
