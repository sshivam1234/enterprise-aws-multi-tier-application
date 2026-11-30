# **Enterprise AWS Multi-Tier Architecture Overview**

## **1. Introduction**

The Enterprise AWS Multi-Tier Application is a cloud infrastructure project designed using Amazon Web Services (AWS).

The architecture separates networking, application, database, and storage components into different layers. This separation helps improve security, manageability, and scalability.

## **2. Architecture Objectives**

- Design a custom AWS VPC.
- Configure public and private subnets.
- Separate internet-facing and private resources.
- Deploy application servers in private subnets.
- Configure an Application Load Balancer.
- Implement Auto Scaling.
- Configure RDS MySQL.
- Implement EBS, EFS, and S3 storage.
- Configure monitoring and logging.

## **3. Architecture Components**

| Layer | AWS Components | Purpose |
|---|---|---|
| Networking | VPC, Subnets, Route Tables | Network isolation and traffic routing |
| Public Access | Internet Gateway, ALB | Internet-facing application access |
| Private Connectivity | NAT Gateway | Outbound internet access for private resources |
| Compute | EC2, AMI, Launch Template | Application hosting |
| Load Balancing | ALB, Target Group | Distribute incoming application traffic |
| Scaling | Auto Scaling Group | Manage application instance capacity |
| Database | Amazon RDS for MySQL | Relational database |
| Storage | EBS, EFS, S3 | Block, shared file, and object storage |
| Security | IAM, Security Groups, Network ACL | Access control and network protection |
| Monitoring | CloudWatch, CloudTrail, SNS | Monitoring, auditing, and notifications |

## **4. Network Architecture**

The project uses a custom VPC named `Enterprise-VPC` with CIDR `10.0.0.0/16` in the AWS Mumbai Region (`ap-south-1`).

The VPC contains public and private subnets across two Availability Zones.

### **Subnet Configuration**

| Subnet Name | Type | CIDR | Availability Zone |
|---|---|---|---|
| Public-Web-1 | Public | `10.0.1.0/24` | ap-south-1a |
| Private-App-1 | Private | `10.0.2.0/24` | ap-south-1a |
| Public-Web-2 | Public | `10.0.4.0/24` | ap-south-1b |
| Private-App-2 | Private | `10.0.5.0/24` | ap-south-1b |

### **Network Connectivity**

- Internet Gateway provides internet connectivity to public resources.
- Regional NAT Gateway provides outbound internet connectivity for private resources.
- Public Route Table routes internet-bound traffic through the Internet Gateway.
- Private Route Table routes internet-bound traffic through the NAT Gateway.

## **5. Application Architecture**

The application layer uses EC2 instances deployed in private subnets.

An internet-facing Application Load Balancer receives incoming HTTP requests and forwards them to registered application targets.

The Auto Scaling Group manages application instance capacity using the `Enterprise-App-LT` Launch Template.

## **6. Architecture Diagram**

```mermaid
flowchart TD
    U["Internet Users"] --> IGW["Internet Gateway"]
    IGW --> ALB["Enterprise-ALB"]
    ALB --> TG["Enterprise-App-TG"]

    TG --> APP1["Application Server 1"]
    TG --> APP2["Application Server 2"]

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

    CT["AWS CloudTrail"] --> LOG["S3 Log Destination"]
```

*Note: This is a logical architecture diagram showing service relationships. It is not a live AWS topology or proof of every configured connection.*

## **7. Application Traffic Flow**

1. Users send HTTP requests from the internet.
2. Requests reach the internet-facing Application Load Balancer.
3. The ALB forwards requests to registered targets in the target group.
4. Application servers process incoming requests.
5. Application servers can communicate with the RDS MySQL database when database access is required.
6. EFS provides shared file storage, while S3 provides object storage.
7. CloudWatch monitors configured AWS metrics.
8. SNS sends notifications when configured alarm conditions are triggered.

## **8. Security Design**

The project uses different security configurations to control access between infrastructure components.

- Public and private resources are separated using subnet architecture.
- Application servers do not require public IP addresses.
- Bastion Host provides controlled SSH access to private application servers.
- ALB-SG allows HTTP traffic from the internet.
- Private-App-SG allows HTTP traffic from ALB-SG and SSH traffic from Bastion-SG.
- RDS-MySQL-SG allows MySQL access from Private-App-SG.
- EFS-SG allows NFS access from Private-App-SG.
- IAM roles provide permissions to supported AWS services.

## **9. High Availability and Scalability**

The architecture uses public and private subnets across two Availability Zones.

The Application Load Balancer is deployed across the two public subnets.

The Auto Scaling Group is configured with the following capacity settings:

| Setting | Value |
|---|---|
| Minimum Capacity | 1 |
| Desired Capacity | 1 |
| Maximum Capacity | 2 |
| Instance Type | t3.micro |

The Application Load Balancer distributes incoming requests across registered healthy targets.

*Note: The current Auto Scaling Group subnet configuration should be reviewed before claiming that Auto Scaling itself operates across both Availability Zones.*

## **10. Monitoring and Auditing**

The project uses the following AWS services:

- **Amazon CloudWatch:** Monitors EC2 CPU utilization.
- **CloudWatch Alarm:** Configured with a CPU threshold greater than 70%.
- **Amazon SNS:** Sends email notifications for configured alarm transitions.
- **AWS CloudTrail:** Records AWS account activity.
- **Amazon S3:** Stores CloudTrail log files.

## **11. Design Considerations**

- Public-facing resources are separated from private application resources.
- Security Groups control communication between infrastructure components.
- NAT Gateway supports outbound internet connectivity from private resources.
- Application Load Balancer distributes incoming HTTP traffic.
- Auto Scaling manages application instance capacity.
- CloudWatch and CloudTrail support monitoring and auditing.

## **12. Conclusion**

This architecture demonstrates the practical use of AWS networking, compute, database, storage, security, load balancing, scaling, and monitoring services.

It provides a foundation for understanding how enterprise-style cloud infrastructure can be organized and managed using AWS services.
