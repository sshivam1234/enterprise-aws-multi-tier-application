# **Internet Gateway and NAT Gateway – Enterprise Multi-Tier Application**

## **1. Overview**

AWS uses Internet Gateway (IGW) and NAT Gateway to provide internet connectivity to resources inside a Virtual Private Cloud (VPC).

In this project:

- Internet Gateway provides internet connectivity to the public network.
- Regional NAT Gateway allows private resources to access the internet for outbound connections.
- Public and private route tables control the traffic flow.

Both gateways are configured as part of the Enterprise-VPC networking architecture in the Mumbai Region (`ap-south-1`).

## **2. Internet Gateway (IGW)**

An Internet Gateway is a VPC component that allows communication between resources in a VPC and the internet.

### **2.1 Configuration**

| Property | Value |
|---|---|
| Component | Internet Gateway |
| VPC | Enterprise-VPC |
| AWS Region | `ap-south-1` |
| Attachment | Enterprise-VPC |

### **2.2 Working**

1. Internet Gateway is attached to the Enterprise-VPC.
2. The public route table contains a default route (`0.0.0.0/0`) pointing to the Internet Gateway.
3. Resources in public subnets can communicate with the internet when they have suitable public IP addressing and security rules.
4. Return traffic is routed through the Internet Gateway.

### **2.3 Route Table Configuration**

The public route table uses the following routes:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | local |
| `0.0.0.0/0` | Internet Gateway |

## **3. NAT Gateway**

A NAT Gateway allows resources in private subnets to initiate connections to the internet without requiring public IP addresses.

### **3.1 NAT Gateway Configuration**

| Property | Value |
|---|---|
| Name | Enterprise-NAT-GW |
| NAT Gateway ID | `nat-1a2127fddc817f2c2` |
| NAT Gateway Type | Regional |
| Connectivity Type | Public |
| AWS Region | `ap-south-1` |
| State | Available |

### **3.2 Working**

1. A private EC2 instance initiates an outbound internet request.
2. The private route table forwards the request to the Regional NAT Gateway.
3. The NAT Gateway translates the private source address.
4. The request reaches the internet through the Internet Gateway.
5. The response returns through the NAT Gateway to the private resource.

### **3.3 Private Route Table Configuration**

| Destination | Target |
|---|---|
| `10.0.0.0/16` | local |
| `0.0.0.0/0` | Regional NAT Gateway |

### **3.4 NAT Gateway Route Table**

The project also contains a route table named `NAT-ROOT-RT`.

| Property | Value |
|---|---|
| Name | NAT-ROOT-RT |
| Route Table ID | `rtb-05175f38329c74f4e` |
| Edge Association | Enterprise-NAT-GW |

Its default route points to the Internet Gateway, allowing the public Regional NAT Gateway to communicate with the internet.

## **4. Difference Between Internet Gateway and NAT Gateway**

| Internet Gateway | NAT Gateway |
|---|---|
| Connects a VPC to the internet. | Provides outbound internet access to private resources. |
| Used by public subnet routing. | Used by private subnet routing. |
| Supports inbound and outbound communication when routing and security allow it. | Does not allow unsolicited inbound connections from the internet. |
| Attached to a VPC. | Created inside a VPC and configured with a connectivity type. |
| No NAT translation is performed. | Performs network address translation. |

## **5. Public and Private Subnet Connectivity**

### **5.1 Public Subnet**

Public subnet resources use the Internet Gateway through the public route table.

Traffic flow:

Resource in
