# **Enterprise AWS Multi-Tier Application – Test Results**

## **1. Overview**

This document records the testing activities and observed results for the Enterprise AWS Multi-Tier Application project.

The purpose of testing is to verify AWS resource configurations, network connectivity, application accessibility, security rules, and monitoring functionality.

## **2. Testing Environment**

| Configuration | Value |
|---|---|
| AWS Region | Mumbai (`ap-south-1`) |
| VPC | Enterprise-VPC |
| VPC CIDR | `10.0.0.0/16` |
| Application Load Balancer | Enterprise-ALB |
| Target Group | Enterprise-App-TG |
| Auto Scaling Group | Enterprise-ASG |
| Database | Amazon RDS for MySQL |
| Application Server | EC2 with Nginx |

## **3. Infrastructure Testing Results**

| Test Case | Expected Result | Observed Result | Status |
|---|---|---|---|
| VPC Configuration | VPC should be created successfully | VPC created with CIDR `10.0.0.0/16` | PASS |
| Subnet Configuration | Public and private subnets should be available | Four project subnets configured across two AZs | PASS |
| Internet Gateway | Public resources should have internet routing | Internet Gateway route configured | PASS |
| NAT Gateway | Private resources should have outbound internet routing | Regional NAT Gateway showed Available status | PASS |
| Route Tables | Public and private routes should be configured | Public and private routes configured | PASS |
| Security Groups | Access should follow configured rules | Project security group rules configured | PASS |
| Nginx Service | Web server should be running | Nginx service showed active (running) | PASS |
| Local Application Test | Application should respond on port 80 | `curl -I http://localhost/` returned HTTP 200 OK | PASS |
| ALB Target Health | Registered targets should become healthy | 2 healthy and 0 unhealthy targets observed after correction | PASS |
| RDS Connectivity | Application should connect to database | Verify using an actual database connection test | NOT VERIFIED |
| EFS Mount | Shared file system should be mounted | EFS mount was configured and checked | PASS |
| S3 Access | EC2 should access permitted S3 resources | Verify using an actual S3 operation | NOT VERIFIED |
| CloudWatch Alarm | CPU alarm should evaluate configured metric | Alarm showed OK status | PASS |
| SNS Notification | Email subscription should be confirmed | Subscription status showed Confirmed | PASS |
| CloudTrail | Trail should deliver log files | Trail showed Logging and log delivery information | PASS |

*Note: PASS indicates the documented configuration or observation was verified. NOT VERIFIED indicates that a successful end-to-end test result has not yet been confirmed.*

## **4. Application Load Balancer Testing**

### **Test Objective**

Verify that the Application Load Balancer can communicate with application servers and identify healthy targets.

### **Testing Commands**

Check Nginx service:

```bash
sudo systemctl status nginx
```

Check port 80:

```bash
sudo ss -tlnp | grep :80
```

Test local HTTP response:

```bash
curl -I http://localhost/
```

### **Observed Results**

- Nginx service was active and running.
- Nginx was listening on port 80.
- Local HTTP request returned `HTTP/1.1 200 OK`.
- Target Group showed 2 healthy targets after the security group correction.

### **Root Cause and Resolution**

Initially, Private-App-SG allowed HTTP traffic from Bastion-SG instead of ALB-SG.

The inbound HTTP rule was corrected to allow traffic from ALB-SG.

After the correction, both registered targets became healthy.

## **5. Network Testing**

The following network configurations were reviewed:

- VPC CIDR and subnet configurations.
- Public and private route tables.
- Internet Gateway routing.
- Regional NAT Gateway status.
- Security Group inbound and outbound rules.
- Network ACL configuration.

These checks help verify the network configuration and identify connectivity issues.

## **6. Monitoring Testing**

### **CloudWatch**

- Metric: CPUUtilization
- Namespace: AWS/EC2
- Statistic: Average
- Threshold: Greater than 70%
- Evaluation Period: 5 minutes
- Alarm Status: OK in the observed screenshot

### **SNS**

- Topic: Enterprise-CloudWatch-Alerts
- Protocol: Email
- Subscription Status: Confirmed

### **CloudTrail**

- Trail: Enterprise-CloudTrail
- Logging Status: Logging
- Multi-Region Trail: Enabled
- Log File Validation: Enabled
- S3 Log Delivery: Configured

## **7. Test Evidence**

The following screenshots can be added to the `screenshots/` folder:

| Screenshot | Purpose |
|---|---|
| `vpc-configuration.png` | VPC configuration |
| `subnet-configuration.png` | Public and private subnets |
| `ec2-instances.png` | EC2 instance status |
| `nginx-service-running.png` | Nginx service status |
| `target-group-healthy.png` | Final ALB target health |
| `rds-mysql-configuration.png` | RDS configuration |
| `efs-configuration.png` | EFS configuration |
| `cloudwatch-cpu-alarm.png` | CloudWatch alarm |
| `cloudtrail-configuration.png` | CloudTrail configuration |

## **8. Future Testing Improvements**

- Perform an end-to-end RDS MySQL connection test.
- Verify EC2-to-S3 access using AWS CLI.
- Test Auto Scaling by changing desired capacity and observing instance launch and termination.
- Verify application access through the ALB DNS name.
- Test application availability after an instance becomes unhealthy.
- Verify SNS notification delivery by triggering a controlled test alarm.
- Perform a private instance outbound connectivity test through NAT Gateway.

## **9. Conclusion**

Testing helps verify the correctness and reliability of AWS infrastructure.

During this project, VPC networking, EC2 services, Nginx, ALB target health, storage configuration, and monitoring resources were reviewed.

The ALB target health issue was identified and resolved by correcting the application security group rule.

Further end-to-end testing can improve confidence in database connectivity, S3 access, and Auto Scaling behavior.
