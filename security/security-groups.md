# **AWS Security Groups Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

AWS Security Groups act as virtual firewalls for AWS resources.

They control inbound and outbound network traffic associated with EC2 instances, Load Balancers, RDS databases, and other supported resources.

In this project, five Security Groups were configured to control communication between the different components of the Enterprise Multi-Tier Application.

## **2. Security Groups Overview**

The following Security Groups belong to `Enterprise-VPC`.

| **Security Group** | **Security Group ID** | **Purpose** |
|---|---|---|
| ALB-SG | `sg-05d144e4673e895d4` | Controls incoming traffic to the Application Load Balancer |
| Bastion-SG | `sg-0f56bc7e91516459a3` | Controls administrative access to the Bastion Host |
| Private-App-SG | `sg-0cee2f88a8c62b6b1` | Controls access to private application servers |
| RDS-MySQL-SG | `sg-04bff0b3494e7d300` | Controls access to the MySQL database |
| EFS-SG | `sg-016d1668d4dc2e99f` | Controls NFS access to shared storage |

## **3. ALB-SG Configuration**

**Purpose:** Controls incoming HTTP traffic to the Application Load Balancer.

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---:|---|
| HTTP | TCP | 80 | `0.0.0.0/0` |

### **Outbound Rules**

| **Type** | **Destination** |
|---|---|
| All Traffic | `0.0.0.0/0` |

The ALB Security Group allows HTTP requests from the internet on port 80.

## **4. Bastion-SG Configuration**

**Purpose:** Controls administrative access to the Bastion Host.

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---:|---|
| SSH | TCP | 22 | My IP |
| Custom TCP | TCP | 8080 | My IP |
| HTTP | TCP | 80 | My IP |

The SSH rule allows administrative access from the configured public IP address.

The Custom TCP and HTTP rules are also restricted to the configured My IP source.

### **Outbound Rules**

| **Type** | **Destination** |
|---|---|
| All Traffic | `0.0.0.0/0` |

## **5. Private-App-SG Configuration**

**Purpose:** Controls network access to private application EC2 instances.

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---:|---|
| SSH | TCP | 22 | Bastion-SG |
| HTTP | TCP | 80 | ALB-SG |

### **Outbound Rules**

| **Type** | **Destination** |
|---|---|
| All Traffic | `0.0.0.0/0` |

### **Important Security Configuration**

- SSH access is allowed only from Bastion-SG.
- HTTP access is allowed only from ALB-SG.
- Application servers do not need direct public internet access to receive ALB traffic.
- Application instances are placed in private subnets.

This configuration helps keep application instances private while allowing the Load Balancer to communicate with them.

## **6. RDS-MySQL-SG Configuration**

**Purpose:** Controls network access to the Amazon RDS MySQL database.

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---:|---|
| MySQL/Aurora | TCP | 3306 | Private-App-SG |

### **Outbound Rules**

| **Type** | **Destination** |
|---|---|
| All Traffic | `0.0.0.0/0` |

### **Important Security Configuration**

- MySQL access is allowed only from Private-App-SG.
- Port 3306 is not exposed directly to the internet.
- Application instances communicate with RDS through the private network.
- Public accessibility of the RDS instance is disabled.

This configuration helps protect the database from unauthorized network access.

## **7. EFS-SG Configuration**

**Purpose:** Controls network access to Amazon Elastic File System (EFS).

### **Inbound Rules**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---:|---|
| NFS | TCP | 2049 | Private-App-SG |

### **Outbound Rules**

| **Type** | **Destination** |
|---|---|
| All Traffic | `0.0.0.0/0` |

### **Important Security Configuration**

- NFS traffic is allowed on TCP port 2049.
- Only application resources associated with Private-App-SG are allowed to connect.
- EFS provides shared file storage to authorized application instances.

## **8. Application Traffic Flow**

The Security Groups control communication between different project components.

The main traffic flow is:

1. Internet users send HTTP requests to the Application Load Balancer.
2. ALB-SG allows incoming HTTP traffic on port 80.
3. Enterprise-ALB forwards requests to application instances.
4. Private-App-SG allows HTTP traffic from ALB-SG.
5. Application instances communicate with RDS through port 3306.
6. Application instances access EFS through NFS port 2049.
7. Administrative SSH access is provided through the Bastion Host.

## **9. Security Group Working**

Security Groups are stateful virtual firewalls.

This means:

- Inbound rules control incoming traffic.
- Outbound rules control outgoing traffic.
- Return traffic for an allowed connection is automatically permitted.
- Security Groups can reference other Security Groups as traffic sources.

For example, Private-App-SG allows HTTP traffic from ALB-SG instead of allowing HTTP traffic from all IP addresses.

## **10. Real Troubleshooting Scenario – ALB Target Health Issue**

During project testing, the Application Load Balancer initially showed unhealthy application targets.

### **Problem**

The ALB could not successfully communicate with the private application instances on port 80.

### **Investigation**

Nginx was running successfully on the application server.

Port 80 was listening, and the local HTTP test returned:

```text
HTTP/1.1 200 OK
```

### **Root Cause**

The Private-App-SG inbound rule allowed HTTP traffic from Bastion-SG instead of ALB-SG.

Therefore, the Load Balancer could not reach the application server.

### **Solution**

Updated the Private-App-SG inbound rules:

| **Type** | **Port** | **Source** |
|---|---:|---|
| SSH | 22 | Bastion-SG |
| HTTP | 80 | ALB-SG |

### **Final Result**

After correcting the Security Group rule:

| **Property** | **Before** | **After** |
|---|---:|---:|
| Healthy Targets | 0 | 2 |
| Unhealthy Targets | 2 | 0 |

Both registered targets became healthy.

This demonstrated the importance of correct Security Group configuration between the Load Balancer and private application instances.

## **11. Troubleshooting Scenarios**

### **Scenario 1: SSH Connection Failed**

**Possible Causes:**

- Incorrect SSH source IP.
- Port 22 is not allowed.
- Incorrect Security Group association.
- Incorrect key pair or SSH credentials.

**Solution:**

Review Bastion-SG inbound rules and verify the SSH connection configuration.

### **Scenario 2: ALB Targets Are Unhealthy**

**Possible Causes:**

- HTTP port 80 is not allowed from ALB-SG.
- Nginx or application service is stopped.
- Incorrect health check configuration.
- Application server is not responding.

**Solution:**

Verify the Private-App-SG inbound HTTP rule and check the application service.

### **Scenario 3: RDS Connection Failed**

**Possible Causes:**

- Port 3306 is not allowed.
- RDS Security Group has an incorrect source.
- Database endpoint or credentials are incorrect.
- Database connectivity is unavailable.

**Solution:**

Verify that RDS-MySQL-SG allows MySQL traffic from Private-App-SG.

### **Scenario 4: EFS Mount Failed**

**Possible Causes:**

- NFS port 2049 is blocked.
- Incorrect EFS Security Group.
- Mount target is unavailable.
- Network connectivity issue.

**Solution:**

Verify that EFS-SG allows NFS traffic from Private-App-SG.

## **12. Security Best Practices**

- Follow the principle of least privilege.
- Allow traffic only on required ports.
- Use Security Group references instead of broad IP ranges wherever possible.
- Restrict SSH access to trusted IP addresses or security groups.
- Avoid exposing private application servers directly to the internet.
- Restrict database access to authorized application resources.
- Allow NFS access only from authorized application resources.
- Review Security Group rules regularly.

## **13. Limitations and Future Improvements**

Possible improvements include:

- Restricting outbound traffic according to application requirements.
- Reviewing Bastion Host access rules.
- Implementing additional application-level security.
- Monitoring network traffic and connection issues.
- Reviewing Security Group rules regularly.
- Removing unnecessary inbound and outbound permissions.

## **14. Conclusion**

AWS Security Groups provide network-level access control for the Enterprise Multi-Tier Application.

In this project, five Security Groups were configured for the Application Load Balancer, Bastion Host, private application servers, RDS MySQL, and EFS.

The project demonstrates inbound and outbound rules, Security Group references, private resource communication, and practical troubleshooting.

Correct Security Group configuration helped establish communication between the Load Balancer and private application instances.
