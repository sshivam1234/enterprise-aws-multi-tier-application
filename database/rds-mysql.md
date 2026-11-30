# **Amazon RDS for MySQL – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon Relational Database Service (Amazon RDS) is a managed database service provided by AWS.

In this project, Amazon RDS for MySQL is used to store and manage application data.

The database is deployed inside the private network of the Enterprise-VPC and is not publicly accessible.

Application servers connect to the database through its private network using MySQL port 3306.

## **2. RDS Instance Configuration**

The following configuration was used for the project:

| **Property** | **Configuration** |
|---|---|
| DB Instance Identifier | `database-1` |
| Database Engine | MySQL |
| Engine Version | `8.4.11` |
| Instance Class | `db.t4g.micro` |
| Storage Type | General Purpose SSD (gp2) |
| Allocated Storage | 20 GiB |
| Storage Autoscaling | Enabled |
| Deployment | Single-AZ |
| Availability Zone | `ap-south-1a` |
| Multi-AZ | No |
| Public Access | No |
| Encryption | Enabled |
| Database Name | `enterprise_db` |
| AWS Region | Mumbai (`ap-south-1`) |

## **3. VPC and Network Configuration**

The RDS instance is configured within the project's custom VPC.

| **Property** | **Value** |
|---|---|
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| Database Subnet Group | Created for RDS |
| Number of Subnets in DB Subnet Group | 4 |
| Public Access | Disabled |
| Availability Zone | `ap-south-1a` |

The RDS database is not directly accessible from the public internet.

It uses a DB subnet group to define the subnets available for database deployment.

The DB subnet group contains four subnets. The RDS instance is currently deployed in `ap-south-1a`.

## **4. Security Group Configuration**

The RDS instance uses the Security Group:

`RDS-MySQL-SG`

### **Inbound Rule**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---:|---|
| MySQL/Aurora | TCP | 3306 | Private-App-SG |

This rule allows application servers associated with `Private-App-SG` to connect to the RDS database.

Other sources are not explicitly allowed by this inbound rule.

### **Outbound Rule**

| **Type** | **Destination** |
|---|---|
| All Traffic | `0.0.0.0/0` |

## **5. Database Endpoint**

The RDS endpoint is used by application servers to connect to the database.

| **Property** | **Value** |
|---|---|
| Endpoint | `database-1.cvuy2648a3j4.ap-south-1.rds.amazonaws.com` |
| Port | `3306` |
| Database Name | `enterprise_db` |
| Engine | MySQL |

The endpoint is used instead of an EC2 instance IP address because AWS manages the database endpoint.

## **6. Database Connectivity**

The application EC2 instance connects to RDS through the private network.

### **Step 1: Connect to the Application Server**

Access the private EC2 instance through the Bastion Host or an authorized management method.

### **Step 2: Install MySQL Client**

For Amazon Linux:

```bash
sudo dnf install mariadb105 -y
```

### **Step 3: Connect to RDS**

```bash
mysql -h database-1.cvuy2648a3j4.ap-south-1.rds.amazonaws.com -P 3306 -u admin -p
```

Enter the database password when prompted.

### **Step 4: Verify Database Connection**

After successful login, run:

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

## **7. Database Testing**

The database connection was tested successfully from a private EC2 instance.

The following SQL commands can be used to test database operations.

### **Create a Table**

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    department VARCHAR(100)
);
```

### **Insert Records**

```sql
INSERT INTO employees (employee_id, employee_name, department)
VALUES
(1, 'Rahul', 'IT'),
(2, 'Aman', 'HR');
```

### **Display Records**

```sql
SELECT * FROM employees;
```

### **Verify Database Tables**

```sql
SHOW TABLES;
```

## **8. How RDS Works in This Project**

1. The user sends a request to the application.
2. The Application Load Balancer forwards the request to a healthy application EC2 instance.
3. The application server communicates with the RDS MySQL database.
4. The RDS Security Group checks the incoming connection.
5. If the connection is allowed, the database processes the SQL query.
6. The database returns the result to the application server.
7. The application sends the response back through the Load Balancer.

## **9. Security Configuration**

The following security configurations are used:

- RDS is deployed without public accessibility.
- Database access is restricted through the RDS Security Group.
- MySQL port 3306 is allowed from Private-App-SG.
- RDS storage encryption is enabled.
- Database access is performed through the private network.
- Database credentials should be stored securely and not hardcoded in application code.

## **10. Important RDS Features**

### **Automated Backups**

Amazon RDS supports automated backups to help recover databases.

Backup retention settings should be reviewed and configured according to project requirements.

### **Storage Autoscaling**

Storage autoscaling is enabled to allow RDS storage capacity to increase when required, subject to configured limits.

### **Encryption**

RDS storage encryption is enabled to protect data at rest.

### **Multi-AZ Deployment**

Multi-AZ deployment provides high availability through a standby database in another Availability Zone.

The current project uses Single-AZ deployment, so Multi-AZ failover is not configured.

## **11. Troubleshooting Scenarios**

### **Scenario 1: Unable to Connect to RDS**

Possible causes:

- Incorrect database endpoint.
- Incorrect username or password.
- MySQL port 3306 is blocked.
- RDS Security Group inbound rule is incorrect.
- Application server is unable to reach the database.

**Troubleshooting Steps:**

1. Verify the RDS instance status.
2. Check the database endpoint and port.
3. Verify the RDS Security Group inbound rule.
4. Confirm that the source is Private-App-SG.
5. Check the database username and password.

### **Scenario 2: Connection Timed Out**

Check:

- RDS Security Group inbound rules.
- Private EC2 Security Group.
- VPC route tables.
- Network ACL rules.
- RDS instance availability.

### **Scenario 3: Access Denied**

Possible causes:

- Incorrect database username.
- Incorrect password.
- Insufficient database privileges.

**Solution:**

Verify the database credentials and ensure that the database user has the required permissions.

## **12. Limitations and Future Improvements**

The current project uses Single-AZ deployment.

Possible improvements include:

- Implementing Multi-AZ deployment for high availability.
- Configuring automated backup retention.
- Monitoring database CPU and storage utilization.
- Implementing least-privilege database access.
- Using AWS Secrets Manager for database credentials.
- Testing database recovery procedures.
- Reviewing database connection security.

## **13. Conclusion**

Amazon RDS for MySQL provides a managed relational database for the Enterprise Multi-Tier Application.

The database is deployed privately inside Enterprise-VPC and accepts MySQL connections from the application Security Group on port 3306.

The private EC2-to-RDS connection was tested successfully.

This implementation demonstrates managed database deployment, private network connectivity, Security Group configuration, encryption, and SQL database operations in AWS.
