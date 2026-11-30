# **AWS Security Groups Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

AWS Security Groups act as virtual firewalls for AWS resources.

They control inbound and outbound network traffic associated with EC2 instances, Load Balancers, RDS databases, and other supported resources.

In this project, five Security Groups were configured to control communication between the different components of the Enterprise Multi-Tier Application.

## **2. Security Groups Overview**

The following Security Groups belong to `Enterprise-VPC`.

| Security Group | Security Group ID | Purpose |
|---|---|---|
| ALB-SG | `sg-05d144e4673e895d4` | Controls incoming traffic to the Application Load Balancer |
| Bastion-SG | `sg-0f56bc7e91516459a3` | Controls administrative access to the Bastion Host |
| Private-App-SG | `sg-0cee2f88a8c62b6b1` | Controls access to private application servers |
| RDS-MySQL-SG | `sg-04bff0b3494e7d300` | Controls access to the MySQL database |
| EFS-SG | `sg-016d1668d4dc2e99f` | Controls NFS access to shared storage |

## **3. ALB-SG Configuration**

**Purpose:** Controls incoming HTTP traffic to the Application Load Balancer.

### **Inbound Rules**

| Type | Protocol | Port | Source |
|---|---|---:|---|
| HTTP | TCP | 80 | `0.0.0.0/0` |

### **Outbound Rules**

| Type | Destination |
|---|---|
| All Traffic | `0.0.0.0/0` |

The ALB Security Group allows HTTP requests from the internet on port 80.

## **4. Bastion-SG Configuration**

**Purpose:** Controls administrative access to the Bastion Host.

### **Inbound Rules**

| Type | Protocol | Port | Source |
|---|---|---:|---|
| SSH | TCP | 22 | My IP |
| Custom TCP | TCP | 8080 | My IP |
| HTTP | TCP | 80 | My IP |

The SSH rule allows administrative access from the configured public IP address.

The Custom TCP and HTTP rules are also restricted to the configured My IP source.

### **Outbound Rules**

| Type | Destination |
|---|---|
| All Traffic | `0.0.0.0/0` |

## **5. Private-App-SG Configuration**

**Purpose:** Controls network access to private application EC2 instances.

### **Inbound Rules**

| Type | Protocol | Port | Source |
|---|---|---:|---|
| SSH | TCP | 22 | Bastion-SG |
| HTTP | TCP | 80 | ALB-SG |

### **Outbound Rules**

| Type | Destination |
|---|---|
| All Traffic | `0.0.0.0/0` |

### **Important Security Configuration**

- SSH access is allowed only from Bastion-SG.
- HTTP access is allowed only from ALB-SG.
- Application servers do not need direct public internet access to receive ALB traffic.

This configuration helps keep application instances private while allowing the Load Balancer to communicate with
