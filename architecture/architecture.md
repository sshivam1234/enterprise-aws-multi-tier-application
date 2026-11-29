AWS Architecture
1. Overview
This project demonstrates the implementation of an Enterprise Multi-Tier Application Infrastructure using Amazon Web Services (AWS).

The infrastructure is designed to provide secure networking, application hosting, database connectivity, scalability, storage, and monitoring.

2. Architecture Components
The project uses the following AWS services:

Amazon VPC: Provides an isolated network environment.

Public Subnets: Host public-facing resources.

Private Subnets: Host application and database resources.

Internet Gateway: Provides internet connectivity to public resources.

NAT Gateway: Allows private resources to access the internet.

Bastion Host: Provides secure administrative access to private EC2 instances.

Amazon EC2: Hosts application workloads.

Application Load Balancer: Distributes incoming application traffic.

Auto Scaling Group: Manages application instance capacity.

Amazon RDS: Provides managed MySQL database services.

Amazon EBS and EFS: Provide block and shared file storage.

Amazon S3: Provides object storage.

Amazon CloudWatch: Monitors AWS resources.

AWS CloudTrail: Records account activity and API events.

3. Multi-Tier Architecture
Public Tier
Public Subnets

Internet Gateway

NAT Gateway

Bastion Host

Application Load Balancer

Application Tier
Private Subnets

Application EC2 Instances

Auto Scaling Group

Database Tier
Private Database Subnets

Amazon RDS MySQL

4. Architecture Flow
Users send requests to the Application Load Balancer.

The Load Balancer forwards requests to application EC2 instances.

Application instances communicate with the RDS database.

Private instances use the NAT Gateway for outbound internet access.

Administrators access private instances through the Bastion Host.

CloudWatch monitors infrastructure metrics.

5. AWS Region
Region: Asia Pacific (Mumbai)

Region Code: ap-south-1

6. Architecture Diagram
Architecture diagram will be added here.

7. Note
This documentation describes the project's intended architecture. Screenshots and configuration details will be added as implementation evidence.
