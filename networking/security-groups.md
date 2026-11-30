# **AWS Security Groups – Enterprise Multi-Tier Application**

## **1. Overview**

AWS Security Groups act as virtual firewalls that control inbound and outbound traffic for AWS resources.

They help protect EC2 instances, Application Load Balancers, RDS databases, and EFS storage by allowing only specified network traffic.

In this project, five Security Groups are configured inside the Enterprise-VPC to control communication between different infrastructure components.

## **2. VPC Details**

| **Configuration** | **Value** |
|---|---|
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| AWS Region | `ap-south-1` |

## **3. Security Group Summary**

The following five project-related Security Groups are documented.

| **Security Group** | **Security Group ID** | **Purpose** |
|---|---|---|
| ALB-SG | `sg-05d144e4673e895d4` | Application Load Balancer traffic |
| Private-App-SG | `sg-0cee2f88a8c62b6b1` | Private application server access |
| Bastion-SG | `sg-0f56bc7e91516459a3` | Bastion Host access |
| RDS-MySQL-SG | `sg-04bff0b3494e7d300` | MySQL database access |
| EFS-SG | `sg-016d1668d4dc2e99f` | Shared EFS storage access |

## **4. ALB-SG**

ALB-SG controls incoming and outgoing traffic for the Application Load Balancer.

### **Configuration**

| **Property** | **Value** |
|---|---|
| Name | ALB-SG |
| Security Group ID | `sg-05d144e4673e895d4` |
| VPC | Enterprise-VPC |

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---|---|
| HTTP | TCP | 80 | `0.0.0.0/0` |

### **Outbound Rules**

| **Type** | **Protocol** | **Port** | **Destination** |
|---|---|---|---|
| All traffic | All | All | `0.0.0.0/0` |

### **Purpose**

- Allows HTTP requests from internet users.
- Controls traffic reaching the Application Load Balancer.
- Allows outbound communication to configured destinations.

## **5. Private-App-SG**

Private-App-SG controls access to application instances running in private subnets.

### **Configuration**

| **Property** | **Value** |
|---|---|
| Name | Private-App-SG |
| Security Group ID | `sg-0cee2f88a8c62b6b1` |
| VPC | Enterprise-VPC |

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---|---|
| HTTP | TCP | 80 | ALB-SG |
| SSH | TCP | 22 | Bastion-SG |

**Source Security Group IDs:**

- ALB-SG: `sg-05d144e4673e895d4`
- Bastion-SG: `sg-0f56bc7e91516459a3`

### **Outbound Rules**

| **Type** | **Protocol** | **Port** | **Destination** |
|---|---|---|---|
| All traffic | All | All | `0.0.0.0/0` |

### **Purpose**

- Allows HTTP traffic from resources associated with ALB-SG.
- Allows SSH access from Bastion-SG.
- Controls network access to private application instances.
- Allows outbound traffic to configured destinations.

## **6. Bastion-SG**

Bastion-SG controls access to the Bastion Host, which provides an administrative entry point for private infrastructure.

### **Configuration**

| **Property** | **Value** |
|---|---|
| Name | Bastion-SG |
| Security Group ID | `sg-0f56bc7e91516459a3` |
| VPC | Enterprise-VPC |

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source Type** | **Source** |
|---|---|---|---|---|
| SSH | TCP | 22 | My IP | My IP (/32) |
| Custom TCP | TCP | 8080 | My IP | My IP (/32) |
| HTTP | TCP | 80 | My IP | My IP (/32) |

### **Outbound Rules**

| **Type** | **Protocol** | **Port** | **Destination** |
|---|---|---|---|
| All traffic | All | All | `0.0.0.0/0` |

### **Purpose**

- Allows SSH access from the configured administrator IP.
- Allows TCP port 8080 access from the configured administrator IP.
- Allows HTTP access from the configured administrator IP.
- Provides an administrative entry point to private resources.

**Security Note:** Review whether ports 8080 and 80 are required on the Bastion Host. Remove unused inbound rules.

## **7. RDS-MySQL-SG**

RDS-MySQL-SG controls network access to the Amazon RDS MySQL database.

### **Configuration**

| **Property** | **Value** |
|---|---|
| Name | RDS-MySQL-SG |
| Security Group ID | `sg-04bff0b3494e7d300` |
| VPC | Enterprise-VPC |

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---|---|
| MySQL/Aurora | TCP | 3306 | Private-App-SG |

**Source Security Group ID:** `sg-0cee2f88a8c62b6b1`

### **Outbound Rules**

| **Type** | **Protocol** | **Port** | **Destination** |
|---|---|---|---|
| All traffic | All | All | `0.0.0.0/0` |

### **Purpose**

- Allows MySQL database connections on TCP port 3306.
- Restricts inbound database access to resources associated with Private-App-SG.
- Does not allow direct database access from all internet addresses.

## **8. EFS-SG**

EFS-SG controls network access to the Amazon Elastic File System.

### **Configuration**

| **Property** | **Value** |
|---|---|
| Name | EFS-SG |
| Security Group ID | `sg-016d1668d4dc2e99f` |
| VPC | Enterprise-VPC |

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---|---|
| NFS | TCP | 2049 | Private-App-SG |

**Source Security Group ID:** `sg-0cee2f88a8c62b6b1`

### **Outbound Rules**

| **Type** | **Protocol** | **Port** | **Destination** |
|---|---|---|---|
| All traffic | All | All | `0.0.0.0/0` |

### **Purpose**

- Allows NFS communication on TCP port 2049.
- Permits application instances associated with Private-App-SG to access shared EFS storage.
- Restricts inbound NFS access to the specified application Security Group.

## **9. Security Group Communication Flow**

The project uses Security Group references to control communication between infrastructure components.

### **Communication Summary**

| **Source** | **Destination** | **Protocol / Port** | **Purpose** |
|---|---|---|---|
| Configured administrator IP | Bastion-SG | TCP 22 | SSH access |
| Configured administrator IP | Bastion-SG | TCP 8080 | Custom TCP access |
| Configured administrator IP | Bastion-SG | TCP 80 | HTTP access |
| Bastion-SG | Private-App-SG | TCP 22 | SSH access |
| ALB-SG | Private-App-SG | TCP 80 | Application HTTP traffic |
| Private-App-SG | RDS-MySQL-SG | TCP 3306 | MySQL database access |
| Private-App-SG | EFS-SG | TCP 2049 | NFS shared storage access |
| Internet users | ALB-SG | TCP 80 | HTTP access |

**Note:** The table represents the configured inbound permissions. Successful communication also depends on routing, resource placement, and other network settings.

## **10. Security Best Practices**

- Follow the principle of least privilege.
- Avoid allowing SSH access from `0.0.0.0/0`.
- Use specific source Security Groups for internal communication.
- Restrict database access to authorized application resources.
- Allow only required ports and protocols.
- Review inbound and outbound rules regularly.
- Remove unused Security Groups and unnecessary rules after verification.

## **11. Troubleshooting Scenarios**

### **Scenario 1: Unable to Connect to Bastion Host**

Possible causes:

- Incorrect administrator public IP in the SSH inbound rule.
- SSH port 22 is blocked.
- Incorrect key pair or SSH credentials.
- Network routing issue.

### **Scenario 2: Unable to Connect to Private EC2**

Possible causes:

- Bastion-SG is not configured as the source in the Private-App-SG SSH rule.
- SSH port 22 is not allowed.
- Incorrect private IP address.
- Network connectivity issue.

### **Scenario 3: Application Cannot Connect to RDS**

Possible causes:

- MySQL port 3306 is not allowed.
- Private-App-SG is not configured as the source.
- Incorrect database endpoint or credentials.
- Database connectivity or routing issue.

### **Scenario 4: Unable to Mount EFS**

Possible causes:

- NFS port 2049 is not allowed.
- Private-App-SG is missing from the EFS-SG inbound rule.
- EFS mount target or network configuration issue.
- Incorrect mount command.

## **12. Limitations and Future Improvements**

Possible improvements include:

- Reviewing outbound rules and restricting unnecessary traffic.
- Updating the Bastion Host allowed IP when the administrator's public IP changes.
- Reviewing unused Security Groups.
- Implementing stronger access controls.
- Monitoring network access and reviewing security configurations regularly.

## **13. Conclusion**

Security Groups provide an important layer of network security in the Enterprise AWS Multi-Tier Application.

The project uses separate Security Groups for the Application Load Balancer, Bastion Host, private application instances, RDS MySQL, and EFS storage.

This separation helps control communication between infrastructure components and restricts access to the required ports and sources.
