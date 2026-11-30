# **Bastion Host Security Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

A Bastion Host is a server used to securely access private resources inside an AWS VPC.

It acts as an entry point for administrators who need to connect to private EC2 instances.

In this project, an EC2 instance named `Enterprise-Bastion-Host` was deployed in the public subnet of Enterprise-VPC.

It provides an administrative access path to private application servers.

## **2. Bastion Host Configuration**

| **Property** | **Configuration** |
|---|---|
| Instance Name | Enterprise-Bastion-Host |
| Instance ID | `i-04dd1f6005e08790c` |
| Instance Type | `t3.micro` |
| VPC | Enterprise-VPC |
| Subnet | Public-Web-1 |
| Availability Zone | `ap-south-1a` |
| Private IP | `10.0.1.21` |
| Public IP | `13.206.239.151` |
| Security Group | Bastion-SG |
| Operating System | Linux/UNIX |

## **3. Purpose of Bastion Host**

The Bastion Host provides controlled administrative access to private EC2 instances.

Its main purposes include:

- Accessing private EC2 instances.
- Providing a controlled SSH entry point.
- Reducing direct exposure of private servers.
- Supporting administrative troubleshooting.
- Separating public and private server access.

## **4. Bastion-SG Configuration**

The Bastion Host uses the Security Group:

`Bastion-SG`

Security Group ID:

`sg-0f56bc7e91516459a3`

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---|---|
| SSH | TCP | 22 | My IP |
| Custom TCP | TCP | 8080 | My IP |
| HTTP | TCP | 80 | My IP |

The inbound rules restrict access to the configured administrator IP address.

### **Outbound Rules**

| **Type** | **Destination** |
|---|---|
| All Traffic | `0.0.0.0/0` |

**Security Note:** Only the ports required for administration and application testing should remain open. Remove unused inbound rules.

## **5. Private Application Server Security**

The private application server uses:

`Private-App-SG`

### **Inbound Rules**

| **Type** | **Port** | **Source** |
|---|---|---|
| SSH | 22 | Bastion-SG |
| HTTP | 80 | ALB-SG |

### **Explanation**

- SSH access is allowed from Bastion-SG.
- HTTP traffic is allowed from ALB-SG.
- The private application server does not require a public IP address for this access design.

This configuration helps prevent direct SSH access from the public internet.

## **6. Bastion Host Access Flow**

The administrative access flow works as follows:

1. An administrator connects to the Bastion Host using SSH.
2. Bastion-SG checks the incoming connection.
3. The SSH connection is allowed from the configured My IP.
4. The administrator uses the Bastion Host to connect to the private application EC2 instance.
5. Private-App-SG allows SSH traffic from Bastion-SG.

## **7. SSH Connectivity**

SSH is used to connect to Linux EC2 instances remotely.

### **Connect to Bastion Host**

Example command:

```bash
ssh -i /path/to/key.pem USERNAME@BASTION_PUBLIC_IP
```

Replace the key path, username, and public IP with the actual values for your instance.

### **Connect to Private Application Server**

After connecting to the Bastion Host, connect to the private application server:

```bash
ssh USERNAME@10.0.2.249
```

Here, `10.0.2.249` is the private IP of `Enterprise-App-Server-1`.

The SSH key must be made available securely to the second SSH connection, for example through SSH agent forwarding. Do not copy your private key onto the Bastion Host unnecessarily.

## **8. Security Best Practices**

- Allow SSH access only from trusted administrator IP addresses.
- Do not assign public IP addresses to private application servers.
- Allow private server SSH access only from Bastion-SG.
- Use secure SSH keys for authentication.
- Avoid opening unnecessary inbound ports.
- Regularly review Security Group rules.
- Consider AWS Systems Manager Session Manager as an alternative to direct SSH access.

## **9. Conclusion**

The Bastion Host provides a controlled administrative entry point to private EC2 instances.

By using Security Groups and SSH access restrictions, the project separates public access from private application server administration and reduces direct exposure of private resources.
