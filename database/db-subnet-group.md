# **RDS DB Subnet Group Configuration**

## **1. Overview**

An Amazon RDS DB Subnet Group is a collection of subnets in a VPC where AWS can deploy an RDS database instance.

It helps RDS identify the network locations available for database deployment.

In this project, a DB Subnet Group was created inside `Enterprise-VPC` for the Amazon RDS MySQL database.

## **2. DB Subnet Group Configuration**

| Property | Configuration |
|---|---|
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| Database Engine | MySQL |
| DB Subnet Group | Created |
| Number of Subnets | 4 |
| AWS Region | Mumbai (`ap-south-1`) |

The DB Subnet Group contains four subnets associated with the project VPC.

## **3. Purpose of DB Subnet Group**

The main purposes are:

- Defines the subnets available for RDS deployment.
- Provides network placement options for database instances.
- Supports deployment across Availability Zones.
- Helps configure private database networking.
- Supports Multi-AZ database deployment when configured.

## **4. How DB Subnet Group Works**

1. Create a VPC.
2. Create subnets in the required Availability Zones.
3. Create an RDS DB Subnet Group.
4. Select the VPC and required subnets.
5. Associate the DB Subnet Group with the RDS database.
6. AWS uses the selected subnet network for database deployment.

## **5. Relationship with RDS MySQL**

In this project, the DB Subnet Group is associated with the RDS MySQL database.

The database is configured with public accessibility disabled.

The RDS Security Group controls which resources can connect to the database.

The DB Subnet Group and Security Group perform different functions:

| Component | Responsibility |
|---|---|
| DB Subnet Group | Defines available network subnets for RDS |
| Security Group | Controls inbound and outbound network traffic |
| RDS Instance | Runs the managed MySQL database |

## **6. Availability Zone Considerations**

A DB Subnet Group can contain subnets from multiple Availability Zones.

This provides AWS with subnet placement options for database deployment.

For this project, the RDS instance was configured as Single-AZ in `ap-south-1a`.

Although the DB Subnet Group contains four subnets, Multi-AZ deployment is not enabled in the current configuration.

## **7. Security Considerations**

- Keep the database private when public access is not required.
- Use appropriate private subnet configurations.
- Restrict database access through Security Groups.
- Allow MySQL port 3306 only from authorized application resources.
- Avoid exposing database instances directly to the internet.

## **8. Troubleshooting**

### **Problem 1: No DB Subnet Group Available**

Possible causes:

- DB Subnet Group has not been created.
- Wrong VPC was selected.
- Subnet configuration is incomplete.

**Solution:** Verify the VPC and create a DB Subnet Group with suitable subnets.

### **Problem 2: Subnet Group Validation Error**

Possible causes:

- Selected subnets do not meet RDS requirements.
- Subnets are associated with the wrong VPC.
- Required Availability Zone
