# **AWS Bastion Host Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

A Bastion Host is an EC2 instance deployed in a public subnet that provides a controlled entry point for accessing resources in private subnets.

In this project, an EC2 instance named `Enterprise-Bastion-Host` is configured as the Bastion Host.

It allows administrative access to private application instances without requiring them to have public IP addresses.

## **2. Bastion Host Configuration**

| **Property** | **Value** |
|---|---|
| Instance Name | Enterprise-Bastion-Host |
| Instance ID | `i-04dd1f6005e08790c` |
| Instance Type | `t3.micro` |
| Instance State | Running |
| AWS Region | `ap-south-1` |
| VPC | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| Subnet | Public-Web-1 |
| Availability Zone | `ap-south-1a` |
| Private IP | `10.0.1.21` |
| Public IP | `13.206.239.151` |
| Security Group | Bastion-SG |
| IAM Role | None |
| IMDSv2 | Required |

## **3. Network Configuration**

The Bastion Host is deployed in the public subnet.

| **Configuration** | **Value** |
|---|---|
| Subnet Name | Public-Web-1 |
| Subnet CIDR | `10.0.1.0/24` |
| Route Table | Custom-Enterprise-Public-Web-RT |
| Default Route | `0.0.0.0/0` |
| Route Target | Internet Gateway |

The public route table allows internet routing through the Internet Gateway.

## **4. Security Group Configuration**

The Bastion Host uses the Security Group `Bastion-SG`.

**Security Group ID:** `sg-0f56bc7e91516459a3`

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---:|---|
| SSH | TCP | 22 | My IP (`/32`) |
| Custom TCP | TCP | 8080 | My IP (`/32`) |
| HTTP | TCP | 80 | My IP (`/32`) |

### **Outbound Rules**

| **Type** | **Protocol** | **Port** | **Destination** |
|---|---|---|---|
| All traffic | All | All | `0.0.0.0/0` |

**Security Note:** The `/32` source represents a single authorized IPv4 address. The actual personal IP address is intentionally not displayed in this documentation.

## **5. Purpose of Bastion Host**

The Bastion Host provides an administrative access point for private infrastructure.

Its main purposes are:

- Provides SSH access to the private application server.
- Avoids assigning public IP addresses to private application instances.
- Restricts administrative access using a specific public IP.
- Provides a controlled entry point into the VPC.

## **6. SSH Connectivity**

The administrator first connects to the Bastion Host using its public IP.

### **Step 1: Connect to Bastion Host**

```bash
ssh -i bastion-key.pem ec2-user@13.206.239.151
```

### **Step 2: Connect to Private Application Server**

After connecting to the Bastion Host, connect to the private application server:

```bash
ssh -i application-key.pem ec2-user@10.0.2.249
```

**Note:** These are example commands. Replace the key filenames and username with the actual configured values. The required private key must be securely available to the SSH client on the Bastion Host.

## **7. Private Application Server Access**

The private application server uses:

| **Property** | **Value** |
|---|---|
| Instance Name | Enterprise-App-Server-1 |
| Private IP | `10.0.2.249` |
| Subnet | Private-App-1 |
| Security Group | Private-App-SG |

The `Private-App-SG` inbound rules allow:

| **Type** | **Port** | **Source** |
|---|---:|---|
| SSH | 22 | Bastion-SG |
| HTTP | 80 | ALB-SG |

This configuration allows administrative SSH access from the Bastion Host and application HTTP traffic from the Application Load Balancer.

## **8. Bastion Host Traffic Flow**

The administrative connection follows this path:

Administrator → Internet → Internet Gateway → Bastion Host → Private Application Server

The Bastion Host acts as the intermediate entry point for SSH access to private application resources.

## **9. Troubleshooting Scenarios**

### **Scenario 1: Unable to Connect to Bastion Host**

Possible causes:

- Incorrect public IP address.
- SSH port 22 is not allowed.
- Administrator's public IP has changed.
- Incorrect SSH key or username.
- Internet Gateway or route table configuration issue.

**Solution:**

- Verify that the EC2 instance is running.
- Check the public IP address.
- Verify the SSH inbound rule in Bastion-SG.
- Confirm that the correct private key and username are being used.

### **Scenario 2: Unable to Connect to Private EC2**

Possible causes:

- Bastion Host connectivity issue.
- Private-App-SG does not allow SSH from Bastion-SG.
- Incorrect private IP address.
- Incorrect SSH key or username.

**Solution:**

- Verify that the Bastion Host is accessible.
- Check the SSH port 22 inbound rule in Private-App-SG.
- Verify that the rule source is Bastion-SG.
- Check the private IP address and SSH credentials.

### **Scenario 3: SSH Connection Timeout**

Possible causes:

- Incorrect route table configuration.
- Security Group restrictions.
- Network ACL restrictions.
- Instance network connectivity problems.

**Solution:**

Review route tables, Security Groups, Network ACLs, and EC2 instance status.

## **10. Security Best Practices**

- Restrict SSH access to trusted IP addresses.
- Avoid allowing SSH access from `0.0.0.0/0`.
- Keep private application instances without public IP addresses.
- Use secure SSH key management.
- Avoid storing private keys in publicly accessible locations.
- Keep the Bastion Host operating system updated.
- Require IMDSv2.
- Monitor administrative access and instance activity.
- Consider AWS Systems Manager Session Manager as an alternative access method.

## **11. Limitations and Future Improvements**

Possible improvements include:

- Using AWS Systems Manager Session Manager for administrative access.
- Implementing stronger SSH key management.
- Enabling centralized access logging.
- Reviewing unnecessary inbound ports.
- Implementing additional administrative access controls.

## **12. Conclusion**

The Bastion Host provides a controlled administrative entry point for accessing private EC2 instances.

In this project, the Bastion Host is deployed in the public subnet, while the application server runs in a private subnet without a public IP address.

This configuration demonstrates secure administrative access, subnet isolation, and Security Group-based traffic control in AWS.
