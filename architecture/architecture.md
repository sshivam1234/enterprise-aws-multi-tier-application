# **AWS Architecture – Enterprise Multi-Tier Application**

## **1. Overview**

This document describes the architecture of the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

The infrastructure is deployed in the AWS Mumbai Region (`ap-south-1`). It uses a custom Virtual Private Cloud (VPC) with public and private subnets distributed across two Availability Zones.

The architecture is designed to host a web application with controlled network access, load balancing, automatic scaling, managed database storage, shared file storage, object storage, monitoring, and auditing.

## **2. Architecture Diagram**

![AWS Multi-Tier Architecture Diagram](AWS%20Multi-Tier%20Architecture%20Diagram.png)


The architecture consists of the following major AWS components:

- Custom VPC
- Two Public Subnets
- Two Private Subnets
- Internet Gateway
- NAT Gateway
- Public and Private Route Tables
- Bastion Host
- Private Application EC2 Instances
- Application Load Balancer
- Auto Scaling Group
- Amazon RDS for MySQL
- Amazon EBS
- Amazon EFS
- Amazon S3
- Amazon CloudWatch
- AWS CloudTrail

*Architecture diagram will be added here.*

## **3. Network Architecture**

### **3.1 Virtual Private Cloud (VPC)**

A custom VPC is created to provide an isolated networking environment for AWS resources.

### **3.2 Subnets**

Four subnets are configured across two Availability Zones:

| **Subnet Type** | **Quantity** | **Purpose** |
|---|---:|---|
| Public Subnets | 2 | Public-facing resources |
| Private Subnets | 2 | Application resources |

### **3.3 Internet Gateway**

An Internet Gateway is attached to the VPC to provide internet connectivity to resources in public subnets.

### **3.4 NAT Gateway**

A NAT Gateway allows resources in private subnets to access the internet for outbound communication without directly exposing them to incoming internet connections.

### **3.5 Route Tables**

Separate public and private route tables are configured to control network traffic.

## **4. Compute Architecture**

### **4.1 Bastion Host**

A Bastion Host is deployed in a public subnet to provide administrative SSH access to private EC2 instances.

### **4.2 Private EC2 Instances**

Application EC2 instances are deployed in private subnets to host application workloads without direct public internet exposure.

## **5. Load Balancing**

### **5.1 Application Load Balancer**

An Application Load Balancer is configured to distribute incoming application traffic across registered targets.

It helps improve application availability and traffic distribution.

## **6. Auto Scaling**

An Auto Scaling Group manages the number of application EC2 instances based on configured scaling policies and health checks.

## **7. Database Architecture**

### **7.1 Amazon RDS for MySQL**

Amazon RDS is configured to provide a managed MySQL database service.

The database is placed in private database subnets and accessed by authorized application resources.

## **8. Storage Architecture**

### **8.1 Amazon EBS**

Amazon EBS provides block-level storage for EC2 instances.

### **8.2 Amazon EFS**

Amazon EFS provides shared file storage that can be accessed by multiple EC2 instances.

### **8.3 Amazon S3**

Amazon S3 provides object storage for application files, backups, and other project data.

## **9. Security Architecture**

Security is managed using:

- IAM Roles and Policies
- EC2 Security Groups
- Network-level access controls
- Private subnet isolation
- Controlled database access

## **10. Monitoring and Auditing**

### **10.1 Amazon CloudWatch**

CloudWatch is used to monitor EC2 performance metrics and configure alarms for infrastructure monitoring.

### **10.2 AWS CloudTrail**

CloudTrail records AWS account activity and API events for auditing purposes.

## **11. Architecture Flow**

1. Users send application requests through the Application Load Balancer.
2. The Load Balancer forwards traffic to registered application EC2 instances.
3. Application instances communicate with the RDS MySQL database.
4. Private instances use the NAT Gateway for outbound internet connectivity.
5. Administrators access private instances through the Bastion Host.
6. EBS, EFS, and S3 provide different storage capabilities.
7. CloudWatch monitors infrastructure metrics and CloudTrail records account activity.

## **12. AWS Region**

| **Configuration** | **Value** |
|---|---|
| AWS Region | Asia Pacific (Mumbai) |
| Region Code | `ap-south-1` |
| Operating System | Amazon Linux 2023 |
| Database | Amazon RDS MySQL |

## **13. Conclusion**

This project demonstrates the implementation of a multi-tier AWS infrastructure using networking, compute, database, storage, security, and monitoring services.

The architecture provides practical experience in designing and managing cloud infrastructure using AWS services.

---

**Note:** This documentation describes the project's architecture. Detailed configuration steps, screenshots, and testing results are maintained in their respective documentation sections.
