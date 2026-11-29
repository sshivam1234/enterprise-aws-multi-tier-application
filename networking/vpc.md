# **AWS VPC – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon Virtual Private Cloud (VPC) provides a logically isolated virtual network in AWS where cloud resources can be launched and managed securely.

This project uses a custom VPC named `Enterprise-VPC` to host the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment.

The VPC is configured with public and private subnets across two Availability Zones to support network isolation, controlled internet connectivity, application hosting, and database communication.

## **VPC Network Architecture Diagram**

![Enterprise AWS Multi-Tier Network Architecture](Enterprise%20AWS%20Multi-Tier%20Network%20Architecture.png)


## **2. VPC Configuration**

The following configuration is used for the custom VPC:

| **Configuration** | **Value** |
|---|---|
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| IPv4 CIDR | `10.0.0.0/16` |
| AWS Region | Asia Pacific (Mumbai) |
| Region Code | `ap-south-1` |
| Availability Zones | ap-south-1a and ap-south-1b |
| IPv6 CIDR | Not configured |

## **3. Subnet Configuration**

The VPC contains two public subnets and two application private subnets across two Availability Zones.

| **Subnet Name** | **Subnet Type** | **CIDR Block** | **Availability Zone** |
|---|---|---|---|
| Public-Web-1 | Public | `10.0.1.0/24` | ap-south-1a |
| Public-Web-2 | Public | `10.0.4.0/24` | ap-south-1b |
| Private-App-1 | Private | `10.0.2.0/24` | ap-south-1a |
| Private-App-2 | Private | `10.0.5.0/24` | ap-south-1b |

## **4. DNS Configuration**

The VPC DNS settings are configured to support internal name resolution.

| **DNS Setting** | **Status** |
|---|---|
| DNS Resolution | Enabled |
| DNS Hostnames | Enabled |

### **4.1 DNS Resolution**

Allows resources within the VPC to use DNS resolution for AWS resource hostnames.

### **4.2 DNS Hostnames**

Allows instances launched in the VPC to receive DNS hostnames.

## **5. Internet Gateway Configuration**

An Internet Gateway is attached to the custom VPC to provide internet connectivity to resources in public subnets.

### **5.1 Configuration**

- Internet Gateway is attached to `Enterprise-VPC`.
- Public Route Table uses the Internet Gateway as its default route.
- Default destination: `0.0.0.0/0`.

## **6. NAT Gateway Configuration**

A Regional NAT Gateway is configured to provide outbound internet connectivity to private resources.

### **6.1 Configuration**

| **Configuration** | **Value** |
|---|---|
| NAT Gateway ID | `nat-1a2127fddc817f2c2` |
| NAT Gateway Name | Enterprise-NAT-GW |
| Availability Mode | Regional |
| Connectivity Type | Public |
| State | Available |
| Elastic IP Allocation | Automatic |

The Regional NAT Gateway provides outbound internet connectivity to private subnet resources without requiring public IPv4 addresses on application instances.

## **7. Route Table Configuration**

Separate route tables are configured to manage public and private network traffic.

### **7.1 Public Route Table**

| **Configuration** | **Value** |
|---|---|
| Name | Custom-Enterprise-Public-Web-RT |
| Route Table ID | `rtb-0edaafaab4a0057ff` |
| Subnet Associations | 2 Public Subnets |

**Routes:**

| **Destination** | **Target** | **Status** |
|---|---|---|
| `10.0.0.0/16` | Local | Active |
| `0.0.0.0/0` | Internet Gateway | Active |

### **7.2 Private Route Table**

| **Configuration** | **Value** |
|---|---|
| Name | Custom-Enterprise-Private-RT |
| Route Table ID | `rtb-06fe22fb00531e090` |
| Subnet Associations | 4 Subnets |

**Routes:**

| **Destination** | **Target** | **Status** |
|---|---|---|
| `10.0.0.0/16` | Local | Active |
| `0.0.0.0/0` | Regional NAT Gateway | Active |

### **7.3 NAT Gateway Route Table**

| **Configuration** | **Value** |
|---|---|
| Name | NAT-ROOT-RT |
| Route Table ID | `rtb-05175f38329c74f4e` |
| Edge Association | Enterprise-NAT-GW |

This route table is associated with the Regional NAT Gateway for its internet connectivity.

## **8. Network Security**

Network access is controlled using AWS Security Groups and subnet-level network configuration.

The infrastructure separates public-facing resources from private application and database resources.

The application EC2 instances do not have public IPv4 addresses assigned.

## **9. Network Traffic Flow**

The network traffic follows this general flow:

1. Internet traffic reaches the VPC through the Internet Gateway.
2. Public-facing resources use the public subnet routing configuration.
3. The Application Load Balancer receives incoming application traffic.
4. Application EC2 instances operate in private subnets.
5. Application instances communicate with the private RDS database.
6. Private resources use the Regional NAT Gateway for outbound internet connectivity.
7. Local VPC routing allows communication between resources according to their security rules.

## **10. VPC Design Considerations**

- A custom VPC provides an isolated network environment.
- Public and private subnets separate different infrastructure resources.
- Two Availability Zones provide infrastructure distribution.
- Internet Gateway provides internet connectivity for public resources.
- Regional NAT Gateway supports outbound connectivity for private resources.
- Route tables control traffic between the VPC and external networks.
- Security Groups control permitted inbound and outbound traffic.

## **11. Limitations and Future Improvements**

The following improvements can be considered for future infrastructure development:

- Review subnet associations and routing for each application and database tier.
- Review Regional NAT Gateway availability and cost according to workload requirements.
- Implement additional network monitoring and traffic analysis.
- Review Network ACLs for additional subnet-level traffic control.
- Regularly review Security Group rules and IAM permissions.
- Document network connectivity and troubleshooting procedures.

## **12. Conclusion**

The custom `Enterprise-VPC` provides the networking foundation for the Enterprise AWS Multi-Tier Application infrastructure.

It combines public and private subnet architecture, Internet Gateway, Regional NAT Gateway, and separate route tables to support controlled network connectivity and secure resource communication.

---

## **Project Summary**

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment

**AWS Region:** `ap-south-1`

**VPC Name:** `Enterprise-VPC`

**VPC CIDR:** `10.0.0.0/16`

**Public Subnets:** 2

**Application Private Subnets:** 2

**Availability Zones:** 2

**NAT Gateway:** Regional NAT Gateway
