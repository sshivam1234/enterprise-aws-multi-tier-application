# **AWS Subnet Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

Subnets are used to divide a Virtual Private Cloud (VPC) into smaller network segments. They help organize AWS resources and control network traffic.

In this project, the `Enterprise-VPC` is divided into four subnets across two Availability Zones in the Mumbai Region (`ap-south-1`).

The subnet architecture includes:

- 2 Public Subnets
- 2 Private Application Subnets
- 2 Availability Zones

Public subnets are designed for internet-facing resources, while private subnets are designed for internal application resources.

## **2. VPC Details**

| Configuration | Value |
|---|---|
| VPC Name | Enterprise-VPC |
| IPv4 CIDR | `10.0.0.0/16` |
| AWS Region | `ap-south-1` |
| Availability Zones | 2 |
| Total Project Subnets | 4 |

## **3. Subnet Configuration**

The following four subnets were created inside the Enterprise-VPC.

| Subnet Name | Subnet Type | CIDR Block | Availability Zone |
|---|---|---|---|
| Public-Web-1 | Public | `10.0.1.0/24` | ap-south-1a |
| Private-App-1 | Private | `10.0.2.0/24` | ap-south-1a |
| Public-Web-2 | Public | `10.0.4.0/24` | ap-south-1b |
| Private-App-2 | Private | `10.0.5.0/24` | ap-south-1b |

## **4. Public Subnets**

Public subnets are network segments that can provide internet connectivity to resources through an Internet Gateway.

### **Public-Web-1**

| Configuration | Value |
|---|---|
| Subnet Name | Public-Web-1 |
| CIDR Block | `10.0.1.0/24` |
| Availability Zone | ap-south-1a |
| Subnet Type | Public |

### **Public-Web-2**

| Configuration | Value |
|---|---|
| Subnet Name | Public-Web-2 |
| CIDR Block | `10.0.4.0/24` |
| Availability Zone | ap-south-1b |
| Subnet Type | Public |

### **Public Subnet Configuration**

- Both public subnets are associated with the custom public route table.
- The public route table contains a default route (`0.0.0.0/0`) pointing to the Internet Gateway.
- These subnets are used for internet-facing infrastructure.
- The Application Load Balancer is deployed across both public subnets.

## **5. Private Application Subnets**

Private subnets are used for internal resources that should not be directly accessible from the public internet.

### **Private-App-1**

| Configuration | Value |
|---|---|
| Subnet Name | Private-App-1 |
| CIDR Block | `10.0.2.0/24` |
| Availability Zone | ap-south-1a |
| Subnet Type | Private |

### **Private-App-2**

| Configuration | Value |
|---|---|
| Subnet Name | Private-App-2 |
| CIDR Block | `10.0.5.0/24` |
| Availability Zone | ap-south-1b |
| Subnet Type | Private |

### **Private Subnet Configuration**

- Private subnets use the custom private route table.
- The private route table contains a default route (`0.0.0.0/0`) pointing to the Regional NAT Gateway.
- Private resources can initiate outbound internet connections through NAT Gateway.
- Resources in private subnets do not require public IP addresses for outbound internet access.

## **6. Availability Zone Distribution**

The project uses two Availability Zones to distribute network resources.

| Availability Zone | Public Subnet | Private Subnet |
|---|---|---|
| ap-south-1a | Public-Web-1 | Private-App-1 |
| ap-south-1b | Public-Web-2 | Private-App-2 |

This design provides subnet distribution across two Availability Zones and supports future infrastructure expansion.

## **7. Subnet Routing**

Subnet routing is controlled through route tables.

### **Public Subnet Routing**

- Local traffic (`10.0.0.0/16`) is routed within the VPC.
- Internet traffic (`0.0.0.0/0`) is routed through the Internet Gateway.

### **Private Subnet Routing**

- Local traffic (`10.0.0.0/16`) is routed within the VPC.
- Outbound internet traffic (`0.0.0.0/0`) is routed through the Regional NAT Gateway.

## **8. Internet Connectivity**

The project uses two gateways for network connectivity.

**Internet Gateway (IGW):**

- Attached to the Enterprise-VPC.
- Provides internet connectivity to eligible resources in public subnets.
- Used by the public route table.

**Regional NAT Gateway:**

- Configured as a public Regional NAT Gateway.
- Allows resources in private subnets to initiate outbound internet connections.
- Private resources are not directly reachable from the internet through NAT Gateway.

## **9. Subnet Security**

Subnet routing controls network paths, while Security Groups and Network ACLs help control traffic.

Security considerations:

- Keep application resources in private subnets.
- Allow only required inbound and outbound traffic.
- Restrict administrative access.
- Avoid unnecessary public IP assignment.
- Follow the principle of least privilege.

## **10. Subnet Design Considerations**

The following design practices are used in this project:

- Separate public and private network segments.
- Distribute subnets across two Availability Zones.
- Use appropriate CIDR blocks.
- Keep internal application resources in private subnets.
- Use route tables to control traffic flow.
- Use NAT Gateway for private subnet outbound connectivity.

## **11. Limitations and Future Improvements**

Possible future improvements include:

- Deploying application instances across both Availability Zones.
- Reviewing subnet capacity as the application grows.
- Implementing stricter Network ACL rules where required.
- Reviewing NAT Gateway cost and availability requirements.
- Adding dedicated database subnet documentation.

## **12. Conclusion**

The subnet architecture divides the Enterprise-VPC into public and private network segments across two Availability Zones.

This design provides better network organization, controlled internet connectivity, and a foundation for deploying a multi-tier application on AWS.

## **Project Summary**

**Project:** Enterprise AWS Multi-Tier Application

**AWS Region:** `ap-south-1`

**VPC:** `Enterprise-VPC`

**VPC CIDR:** `10.0.0.0/16`

**Public Subnets:** 2

**Private Application Subnets:** 2

**Availability Zones:** 2

**Internet Gateway:** Configured

**NAT Gateway:** Regional NAT Gateway
