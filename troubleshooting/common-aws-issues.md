# **Common AWS Issues and Troubleshooting**

## **1. Overview**

This document covers common issues that may occur while deploying and managing the Enterprise AWS Multi-Tier Application infrastructure.

It includes troubleshooting steps for:

- EC2 instances
- Application Load Balancer
- Auto Scaling
- RDS MySQL
- EFS
- NAT Gateway
- Security Groups
- Network Connectivity

The purpose of this document is to identify common infrastructure problems, understand their root causes, and apply appropriate solutions.

## **2. General Troubleshooting Workflow**

The following flowchart represents the general troubleshooting process followed while managing the AWS infrastructure.

```mermaid
flowchart TD
    A["Application Issue"] --> B["Check EC2 Instance"]
    B --> C["Check Nginx Service"]
    C --> D["Check Port 80"]
    D --> E["Check Security Group"]
    E --> F["Check ALB Target Health"]
    F --> G{"Target Healthy?"}
    G -->|No| H["Identify Root Cause"]
    H --> I["Apply Configuration Fix"]
    I --> F
    G -->|Yes| J["Verify Application Access"]
```

## **3. Application Load Balancer Target Health Issue**

### **Problem**

The Application Load Balancer Target Group initially showed unhealthy targets.

### **Possible Causes**

- Application server was not running.
- Nginx was not listening on port 80.
- Health check path was incorrect.
- Security Group did not allow HTTP traffic from the ALB.

### **Troubleshooting Commands**

**Check Nginx service:**

```bash
sudo systemctl status nginx
```

**Check port 80:**

```bash
sudo ss -tlnp | grep :80
```

**Test the application locally:**

```bash
curl -I http://localhost/
```

### **Root Cause in This Project**

The Private-App-SG security group initially allowed HTTP traffic from Bastion-SG instead of ALB-SG.

As a result, the Application Load Balancer could not successfully communicate with the application servers for health checks.

### **Solution**

Updated the Private-App-SG inbound security group rules:

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Bastion-SG |
| HTTP | 80 | ALB-SG |

After updating the security group, both registered targets became healthy.

### **Troubleshooting Result**

- Before correction: Targets were unhealthy.
- After correction: 2 healthy targets and 0 unhealthy targets were displayed.

## **4. EC2 Instance Connection Issues**

### **Possible Causes**

- Incorrect security group rules.
- Incorrect SSH username or key pair.
- Instance is stopped or terminated.
- Network routing issues.
- SSH port 22 is not allowed.

### **Troubleshooting**

Check the EC2 instance state in the AWS Management Console.

Verify:

- Instance is running.
- Correct key pair is selected.
- SSH port 22 is allowed from the authorized source.
- Bastion Host is accessible.
- Network routing is configured correctly.

## **5. NAT Gateway Connectivity Issues**

### **Possible Causes**

- NAT Gateway is unavailable.
- Private route table has an incorrect route.
- NAT Gateway does not have internet connectivity.
- Public route table does not have an Internet Gateway route.

### **Troubleshooting**

Verify the following:

- NAT Gateway state is Available.
- Private route table has `0.0.0.0/0` pointing to the NAT Gateway.
- NAT Gateway has a valid public connectivity configuration.
- NAT Gateway has a working route to the Internet Gateway.

## **6. RDS MySQL Connection Issues**

### **Possible Causes**

- Incorrect database endpoint.
- Incorrect username or password.
- MySQL port 3306 is blocked.
- RDS security group does not allow application server traffic.
- Database is not available.

### **Troubleshooting**

Verify:

- RDS instance status is Available.
- Database endpoint is correct.
- Port 3306 is allowed from Private-App-SG.
- Database credentials are correct.
- Application server can reach the database.

## **7. EFS Mounting Issues**

### **Possible Causes**

- EFS mount helper is missing.
- NFS port 2049 is blocked.
- EFS mount target is unavailable.
- Incorrect file system ID.

### **Troubleshooting Commands**

**Check mounted file systems:**

```bash
df -hT
```

**Check EFS mount:**

```bash
mount | grep efs
```

**Mount EFS:**

```bash
sudo mount -t efs -o tls fs-xxxxxxxx:/ /mnt/efs
```

Replace the example file system ID with the actual EFS file system ID.

Verify that EFS-SG allows NFS TCP 2049 from Private-App-SG.

## **8. Auto Scaling Issues**

### **Possible Causes**

- Launch Template configuration is incorrect.
- AMI is unavailable.
- Instance type is not available.
- Security group configuration is incorrect.
- Health checks are failing.

### **Troubleshooting**

Verify:

- Auto Scaling Group desired, minimum, and maximum capacity.
- Launch Template and AMI configuration.
- Instance launch status.
- Auto Scaling activity history.
- Target Group health status.

## **9. Security Group Connectivity Issues**

### **Troubleshooting Checklist**

| Security Group | Port | Allowed Source |
|---|---:|---|
| ALB-SG | 80 | `0.0.0.0/0` |
| Private-App-SG | 22 | Bastion-SG |
| Private-App-SG | 80 | ALB-SG |
| RDS-MySQL-SG | 3306 | Private-App-SG |
| EFS-SG | 2049 | Private-App-SG |

Always follow the principle of least privilege when configuring security group rules.

## **10. Troubleshooting Best Practices**

- Check AWS resource status before making changes.
- Review security group and route table configurations.
- Check service logs and application status.
- Verify connectivity between infrastructure components.
- Review CloudWatch metrics and alarms.
- Make one configuration change at a time.
- Document the root cause and solution.
- Avoid opening unnecessary ports to the internet.

## **11. Screenshots**

Add the following screenshots to the `screenshots/` folder to document the troubleshooting process:

1. `alb-unhealthy-targets.png` – Initial unhealthy target status, if the screenshot is available.
2. `nginx-service-running.png` – Nginx service status.
3. `security-group-correction.png` – Corrected Private-App-SG inbound rules.
4. `alb-healthy-targets.png` – Final target group status showing 2 healthy targets and 0 unhealthy targets.

These screenshots provide evidence of the troubleshooting process and the final result.

## **12. Conclusion**

Troubleshooting is an important part of managing cloud infrastructure.

Identifying the root cause, checking network connectivity, reviewing security configurations, and monitoring AWS resources help maintain a reliable and secure application environment.

This document records the troubleshooting process and solutions relevant to the Enterprise AWS Multi-Tier Application project.
