# **AWS Route Table Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

An AWS Route Table contains rules called routes that determine where network traffic from a subnet or gateway is directed.

In this project, route tables are used to control communication between the VPC, the internet, and private network resources.

The Enterprise-VPC contains four route tables:

- Custom Public Route Table
- Custom Private Route Table
- NAT Gateway Route Table
- Default Main Route Table

The project uses custom route tables for its public and private network routing.

## **2. VPC Details**

| Configuration | Value |
|---|---|
| VPC Name | Enterprise-VPC |
| VPC CIDR | `10.0.0.0/16` |
| AWS Region | `ap-south-1` |
| Public Subnets | 2 |
| Private Application Subnets | 2 |

## **3. Route Table Summary**

| Route Table Name | Route Table ID | Purpose |
|---|---|---|
| Custom-Enterprise-Public-Web-RT | `rtb-0edaafaab4a0057ff` | Public subnet routing |
| Custom-Enterprise-Private-RT | `rtb-06fe22fb00531e090` | Private subnet routing |
| NAT-ROOT-RT | `rtb-05175f38329c74f4e` | NAT Gateway edge routing |
| Root-Enterprise-VPC-RT | `rtb-0aa04b91c813ba7ed` | Default Main Route Table |

## **4. Public Route Table**

The public route table controls network traffic for the public subnets.

### **Configuration**

| Property | Value |
|---|---|
| Name | Custom-Enterprise-Public-Web-RT |
| Route Table ID | `rtb-0edaafaab4a0057ff` |
| VPC | Enterprise-VPC |
| Subnet Associations | 2 |

### **Routes**

| Destination | Target | Purpose |
|---|---|---|
| `10.0.0.0/16` | local | Internal VPC communication |
| `0.0.0.0/0` | Internet Gateway (IGW) | Internet connectivity |

### **Subnet Associations**

- Public-Web-1 (`10.0.1.0/24`)
- Public-Web-2 (`10.0.4.0/24`)

### **Working**

1. Resources in the public subnets send traffic to the route table.
2. Traffic within the VPC uses the local route.
3. Internet-bound traffic follows the default route to the Internet Gateway.
4. Resources also require suitable public IP addressing and security rules for direct internet communication.

## **5. Private Route Table**

The private route table manages traffic from private subnets.

### **Configuration**

| Property | Value |
|---|---|
| Name | Custom-Enterprise-Private-RT |
| Route Table ID | `rtb-06fe22fb00531e090` |
| VPC | Enterprise-VPC |
| Subnet Associations | 4 |

### **Routes**

| Destination | Target | Purpose |
|---|---|---|
| `10.0.0.0/16` | local | Internal VPC communication |
| `0.0.0.0/0` | Regional NAT Gateway | Outbound internet connectivity |

### **Working**

1. Private resources send network traffic through the private route table.
2. Internal VPC traffic uses the local route.
3. Internet-bound outbound traffic is forwarded to the Regional NAT Gateway.
4. NAT Gateway allows private resources to initiate outbound internet connections without requiring public IP addresses.

**Note:** The private route table has four subnet associations. The exact four associated subnet names should be verified from the AWS Console before listing them individually.

## **6. NAT Gateway Route Table**

The NAT Gateway route table is associated with the Regional NAT Gateway through an edge association.

### **Configuration**

| Property | Value |
|---|---|
| Name | NAT-ROOT-RT |
| Route Table ID | `rtb-05175f38329c74f4e` |
| Edge Association | Enterprise-NAT-GW |
| NAT Gateway Type | Regional |
| Connectivity Type | Public |

### **Routes**

| Destination | Target |
|---|---|
| `10.0.0.0/16` | local |
| `0.0.0.0/0` | Internet Gateway |

### **Working**

- This route table is associated with the NAT Gateway.
- The Internet Gateway provides the NAT Gateway with internet connectivity.
- The NAT Gateway enables outbound internet access for private network resources.

## **7. Default Main Route Table**

AWS automatically creates a Main Route Table when a VPC is created.

In this project, the automatically created route table is named `Root-Enterprise-VPC-RT`.

### **Configuration**

| Property | Value |
|---|---|
| Name | Root-Enterprise-VPC-RT |
| Route Table ID | `rtb-0aa04b91c813ba7ed` |
| VPC | Enterprise-VPC |
| Main Route Table | Yes |
| Explicit Subnet Associations | None |

### **Routes**

| Destination | Target | Status |
|---|---|---|
| `10.0.0.0/16` | local | Active |

### **Purpose**

- Automatically created with the VPC.
- Provides the default routing configuration for subnets that are not explicitly associated with another route table.
- Contains the local route for communication within the VPC.

### **Project Usage**

The project uses custom route tables for its public and private routing requirements. The default Main Route Table is retained as the VPC's main route table and is not explicitly associated with project subnets.

## **8. Network Traffic Flow**

The route tables control how network traffic moves through the VPC.

### **Public Subnet Traffic Flow**

Internet → Internet Gateway → Public Subnet

### **Private Subnet Outbound Traffic Flow**

Private Resource → Private Route Table → Regional NAT Gateway → Internet Gateway → Internet

### **Internal VPC Traffic Flow**

VPC Resource → Local Route (`10.0.0.0/16`) → Destination VPC Resource

## **9. Route Table Design Considerations**

- Use separate route tables for public and private subnets.
- Configure the Internet Gateway route only where direct internet routing is required.
- Use NAT Gateway for outbound internet connectivity from private subnets.
- Keep the local route for internal VPC communication.
- Associate subnets with the appropriate route table.
- Review route table associations before deploying new resources.
- Retain the default Main Route Table unless there is a specific reason to change it.

## **10. Security Considerations**

- Avoid exposing private application resources directly to the internet.
- Use Security Groups to control instance-level traffic.
- Use Network ACLs when subnet-level traffic filtering is required.
- Restrict unnecessary inbound and outbound traffic.
- Review routing configurations regularly.

## **11. Limitations and Future Improvements**

Possible improvements include:

- Reviewing all subnet associations and documenting each association.
- Implementing more detailed network traffic restrictions.
- Reviewing NAT Gateway cost and availability requirements.
- Monitoring network connectivity and troubleshooting routing issues.
- Reviewing IPv6 routing if IPv6 is introduced in the future.

## **12. Conclusion**

Route tables play an important role in controlling network communication inside the Enterprise-VPC.

This project uses custom public and private route tables along with a Regional NAT Gateway route table to manage internet connectivity and internal network traffic.

The automatically created Main Route Table is also documented to provide a complete overview of the VPC routing configuration.
