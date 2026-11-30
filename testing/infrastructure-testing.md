# **AWS Infrastructure Testing and Validation – Enterprise Multi-Tier Application**

## **1. Overview**

Infrastructure testing is performed to verify that all AWS resources are configured correctly and can communicate with each other.

In this project, different AWS components were configured and tested, including VPC, EC2, Application Load Balancer, RDS, EBS, EFS, S3, CloudWatch, SNS, and CloudTrail.

The purpose of this documentation is to describe the testing procedures, verification commands, expected results, and troubleshooting scenarios.

## **2. Testing Environment**

| Property | Configuration |
|---|---|
| Project | Enterprise Multi-Tier Application |
| AWS Region | Mumbai (`ap-south-1`) |
| VPC Name | Enterprise-VPC |
| VPC CIDR | `10.0.0.0/16` |
| Public Subnets | 2 |
| Private Application Subnets | 2 |
| Bastion Host | Enterprise-Bastion-Host |
| Application Server | Enterprise-App-Server-1 |
| Load Balancer | Enterprise-ALB |
| Target Group | Enterprise-App-TG |
| Database | Amazon RDS for MySQL |
| Storage | EBS, EFS, S3 |

## **3. AWS Infrastructure Architecture Diagram**

The following diagram represents the overall AWS infrastructure and the relationship between the different services used in the Enterprise Multi-Tier Application.

```mermaid
flowchart TB
    USER["Internet Users"] --> IGW["Internet Gateway"]
    IGW --> ALB["Application Load Balancer<br/>Enterprise-ALB"]

    subgraph VPC["Enterprise-VPC - 10.0.0.0/16"]
        
        subgraph PUBLIC["Public Subnets - ap-south-1a and ap-south-1b"]
            ALB
            BASTION["Bastion Host<br/>Enterprise-Bastion-Host"]
            NAT["Regional NAT Gateway"]
        end

        subgraph PRIVATE["Private Application Subnets"]
            TG["Target Group<br/>Enterprise-App-TG"]
            APP1["Application EC2<br/>Enterprise-App-Server-1"]
            APP2["Application EC2<br/>Auto Scaling Managed Instance"]
        end

        subgraph DB["Database Layer"]
            RDS["Amazon RDS<br/>MySQL"]
        end

        ALB --> TG
        TG --> APP1
        TG --> APP2

        BASTION --> APP1

        APP1 --> RDS
        APP2 --> RDS

        APP1 --> EBS["Amazon EBS<br/>Block Storage"]
        APP1 --> EFS["Amazon EFS<br/>Shared File Storage"]
        APP2 --> EFS

        NAT -. "Outbound connectivity" .-> APP1
        NAT -. "Outbound connectivity" .-> APP2
    end

    APP1 --> S3["Amazon S3<br/>Application Files and Backups"]
    APP2 --> S3

    APP1 --> CW["Amazon CloudWatch<br/>CPU Monitoring"]
    CW --> ALARM["CPU Alarm<br/>Above 70%"]
    ALARM --> SNS["Amazon SNS<br/>Enterprise-CloudWatch-Alerts"]
    SNS --> EMAIL["Confirmed Email Subscription"]

    AWS["AWS Account Activity"] --> CT["AWS CloudTrail"]
    CT --> LOGS["Amazon S3<br/>CloudTrail Audit Logs"]
```

### **Architecture Explanation**

1. **Internet Layer:** Users send HTTP requests through the internet to the Application Load Balancer.
2. **Public Layer:** The internet-facing ALB and Bastion Host are deployed in public subnets. The Regional NAT Gateway provides outbound connectivity for private resources.
3. **Application Layer:** Private EC2 instances run the application using Nginx.
4. **Database Layer:** Application instances communicate with the private RDS MySQL database.
5. **Storage Layer:** EBS provides block storage, EFS provides shared file storage, and S3 stores application files and backups.
6. **Monitoring Layer:** CloudWatch monitors EC2 CPU utilization and sends configured alarm notifications through SNS.
7. **Auditing Layer:** CloudTrail records supported AWS account activity and delivers audit logs to S3.

**Note:** The diagram represents the logical architecture. It does not claim that every resource has been tested together in a complete end-to-end application deployment.

## **4. VPC and Subnet Testing**

### **Objective**

Verify the VPC configuration and subnet network setup.

### **Verification Steps**

1. Open the AWS VPC Console.
2. Select Your VPCs.
3. Verify `Enterprise-VPC`.
4. Check its CIDR block.
5. Verify the public and private subnet configurations.
6. Check Internet Gateway and NAT Gateway connectivity.
7. Review public and private route tables.

### **Expected Configuration**

| Component | Expected Configuration |
|---|---|
| VPC CIDR | `10.0.0.0/16` |
| Public Subnets | 2 |
| Private Application Subnets | 2 |
| Internet Gateway | Attached |
| NAT Gateway | Available |
| DNS Resolution | Enabled |
| DNS Hostnames | Enabled |

## **5. Bastion Host Connectivity Testing**

### **Objective**

Verify SSH access to the public Bastion Host.

### **Command**

```bash
ssh -i /path/to/key.pem USERNAME@BASTION_PUBLIC_IP
```

Replace the key path, username, and public IP with the actual instance details.

### **Expected Result**

- SSH connection should be established.
- Administrator should be able to access the Bastion Host.
- Access should be restricted according to Bastion-SG rules.

## **6. Private EC2 Connectivity Testing**

### **Objective**

Verify administrative connectivity from the Bastion Host to the private application server.

### **Command**

```bash
ssh -i /path/to/key.pem USERNAME@PRIVATE_EC2_IP
```

### **Expected Result**

- Private EC2 should be accessible through the Bastion Host.
- SSH access should be allowed from Bastion-SG.
- Private application instances should not require public IP addresses.

## **7. Nginx Web Server Testing**

### **Objective**

Verify that the application web server is running and responding to HTTP requests.

### **Check Nginx Service**

```bash
sudo systemctl status nginx
```

### **Check Port 80**

```bash
sudo ss -tlnp | grep :80
```

### **Test HTTP Response**

```bash
curl -I http://localhost/
```

### **Observed Result**

During troubleshooting, Nginx was running and listening on port 80.

The local HTTP request returned:

```text
HTTP/1.1 200 OK
Server: nginx
```

This confirmed successful local HTTP service response at the time of testing.

## **8. Application Load Balancer Testing**

### **Objective**

Verify that the Application Load Balancer forwards HTTP requests to application servers.

### **Configuration**

| Property | Value |
|---|---|
| Load Balancer | Enterprise-ALB |
| Type | Application Load Balancer |
| Scheme | Internet-facing |
| Listener | HTTP |
| Listener Port | 80 |
| Target Group | Enterprise-App-TG |

### **Testing Steps**

1. Open the EC2 Console.
2. Navigate to Load Balancers.
3. Select `Enterprise-ALB`.
4. Copy its DNS name.
5. Open the DNS name in a browser or use curl.

Example:

```bash
curl -I http://ENTERPRISE-ALB-DNS-NAME
```

### **Expected Result**

The Load Balancer should forward requests to healthy registered targets.

## **9. Target Group Health Check Testing**

### **Objective**

Verify the health status of registered application EC2 instances.

### **Health Check Configuration**

| Property | Value |
|---|---|
| Protocol | HTTP |
| Path | `/` |
| Port | Traffic Port |
| Healthy Threshold | 5 |
| Unhealthy Threshold | 2 |
| Timeout | 5 seconds |
| Interval | 30 seconds |
| Success Codes | 200 |

### **Observed Result**

During final verification, the Target Group showed:

| Target Status | Count |
|---|---:|
| Total Targets | 2 |
| Healthy | 2 |
| Unhealthy | 0 |
| Initial | 0 |
| Draining | 0 |

Both targets were healthy in the final verification screenshot.

## **10. RDS MySQL Connectivity Testing**

### **Objective**

Verify connectivity between the private application server and RDS MySQL.

### **Connect to RDS**

```bash
mysql -h RDS_ENDPOINT -P 3306 -u admin -p
```

Replace `RDS_ENDPOINT` with the actual RDS endpoint.

### **Verify Database**

```sql
SHOW DATABASES;
```

Select the project database:

```sql
USE enterprise_db;
```

Verify the selected database:

```sql
SELECT DATABASE();
```

### **Expected Result**

- MySQL connection should be established.
- The project database should be accessible.
- Database operations should work according to the configured permissions.

## **11. EBS Storage Testing**

### **Objective**

Verify EBS volume attachment, filesystem creation, and mounting.

### **Check Block Devices**

```bash
lsblk
```

### **Check Mounted Filesystems**

```bash
df -hT
```

### **Check Filesystem UUID**

```bash
sudo blkid
```

### **Verify Persistent Mount Configuration**

```bash
sudo mount -a
```

### **Expected Result**

- EBS volume should be visible.
- Filesystem should be formatted with XFS.
- Volume should be mounted at `/data`.
- `/etc/fstab` configuration should work without errors.

## **12. EFS Storage Testing**

### **Objective**

Verify that the EFS file system is mounted on the application EC2 instance.

### **Check EFS Mount**

```bash
df -hT
```

### **Check Mount Details**

```bash
mount | grep efs
```

### **Create a Test File**

```bash
sudo touch /mnt/efs/test-file.txt
```

### **Verify the File**

```bash
ls -l /mnt/efs
```

### **Expected Result**

- EFS should be mounted at `/mnt/efs`.
- The mount should use the NFS protocol.
- Application instances should be able to access shared files according to their permissions.

## **13. Amazon S3 Access Testing**

### **Objective**

Verify S3 access using the EC2 IAM role.

### **Check AWS Identity**

```bash
aws sts get-caller-identity
```

### **List S3 Buckets**

```bash
aws s3 ls
```

### **Upload a Test File**

```bash
aws s3 cp test.txt s3://YOUR-BUCKET-NAME/
```

### **List Bucket Objects**

```bash
aws s3 ls s3://YOUR-BUCKET-NAME/
```

### **Expected Result**

- AWS CLI should identify the attached IAM role.
- S3 operations should work according to IAM and bucket permissions.
- Unauthorized operations should be denied.

## **14. CloudWatch Alarm Testing**

### **Objective**

Verify CPU utilization monitoring and alarm configuration.

### **Alarm Configuration**

| Property | Value |
|---|---|
| Alarm Name | Enterprise-App-Server-1-High-CPU |
| Metric | CPUUtilization |
| Statistic | Average |
| Threshold | Greater than 70% |
| Period | 5 minutes |
| Datapoints to Alarm | 1 out of 1 |
| Alarm Actions | Enabled |
| SNS Topic | Enterprise-CloudWatch-Alerts |

### **Observed Result**

The CloudWatch alarm was in the OK state during screenshot verification.

The CPU utilization graph remained below the configured threshold.

## **15. SNS Notification Testing**

### **Objective**

Verify the SNS topic and email subscription configuration.

### **Verified Configuration**

| Property | Value |
|---|---|
| Topic Name | Enterprise-CloudWatch-Alerts |
| Topic Type | Standard |
| Protocol | EMAIL |
| Subscription Count | 1 |
| Subscription Status | Confirmed |

The email address is intentionally hidden for privacy.

### **Testing Steps**

1. Open Amazon SNS.
2. Select `Enterprise-CloudWatch-Alerts`.
3. Open the Subscriptions section.
4. Verify that the subscription status is Confirmed.
5. Review the CloudWatch alarm action configuration.

**Note:** Subscription confirmation was verified. Actual alarm-triggered email delivery was not independently tested.

## **16. CloudTrail Logging Testing**

### **Objective**

Verify AWS account activity logging.

### **Verified Configuration**

| Property | Value |
|---|---|
| Trail Name | Enterprise-CloudTrail |
| Logging Status | Logging |
| Multi-Region Trail | Yes |
| Log
