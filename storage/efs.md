# **Amazon EFS Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon Elastic File System (Amazon EFS) is a scalable, managed file storage service provided by AWS.

It allows multiple EC2 instances to access a shared file system simultaneously.

In this project, Amazon EFS was configured to provide shared storage for application servers inside the `Enterprise-VPC`.

The EFS file system was mounted on an EC2 instance at `/mnt/efs`.

## **2. What is Amazon EFS?**

Amazon EFS provides shared file storage that can be accessed by multiple Linux-based EC2 instances.

It is commonly used for:

- Shared application files.
- User-uploaded files.
- Shared content between servers.
- Application data.
- Centralized file storage.

## **3. EFS Configuration Overview**

| **Property** | **Configuration** |
|---|---|
| Service | Amazon EFS |
| VPC | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| Security Group | EFS-SG |
| Protocol | NFS |
| Port | 2049 |
| Mount Directory | `/mnt/efs` |
| Mount Utility | `amazon-efs-utils` |

## **4. Create an EFS File System**

### **Steps**

1. Open the AWS Management Console.
2. Search for Amazon EFS.
3. Select **Create file system**.
4. Enter the required file system name.
5. Select `Enterprise-VPC`.
6. Review the network configuration.
7. Create the file system.

Amazon EFS creates mount targets to provide network access to the file system from the selected Availability Zones.

## **5. Security Group Configuration**

The EFS file system uses the Security Group:

`EFS-SG`

### **Inbound Rule**

| **Type** | **Protocol** | **Port** | **Source** |
|---|---|---|---|
| NFS | TCP | 2049 | Private-App-SG |

This rule allows application EC2 instances associated with `Private-App-SG` to connect to EFS using NFS.

### **Outbound Rule**

| **Type** | **Destination** |
|---|---|
| All Traffic | `0.0.0.0/0` |

## **6. Connect to the EC2 Instance**

Connect to the application EC2 instance using an authorized access method.

The EC2 instance must have network connectivity to the EFS mount target.

## **7. Install Amazon EFS Utilities**

Install the EFS utilities package on the EC2 instance.

For Amazon Linux:

```bash
sudo yum install -y amazon-efs-utils
```

The `amazon-efs-utils` package provides utilities that simplify mounting Amazon EFS file systems.

### **Verify Installation**

```bash
rpm -q amazon-efs-utils
```

## **8. Create the Mount Directory**

Create a directory where the EFS file system will be mounted.

```bash
sudo mkdir -p /mnt/efs
```

The `/mnt/efs` directory acts as the mount point.

## **9. Mount the EFS File System**

Use the EFS file system ID in the mount command.

```bash
sudo mount -t efs -o tls fs-YOUR_EFS_ID:/ /mnt/efs
```

Replace `fs-YOUR_EFS_ID` with the actual EFS file system ID.

The `tls` option enables encryption in transit for the EFS connection.

## **10. Verify the EFS Mount**

### **Check the Mounted Filesystem**

```bash
df -hT
```

### **Check the Mount Details**

```bash
mount | grep efs
```

If the mount is successful, the EFS file system should appear in the output with `/mnt/efs` as its mount point.

## **11. Test Shared Storage**

Create a test file inside the EFS mount directory:

```bash
sudo touch /mnt/efs/test-file.txt
```

### **Verify the File**

```bash
ls -l /mnt/efs
```

This helps verify that the mounted EFS directory is accessible.

If multiple EC2 instances mount the same EFS file system, they can access shared files according to their file permissions.

## **12. EFS Working Architecture**

The project follows this storage connectivity flow:

1. An application EC2 instance accesses the EFS mount point.
2. The EC2 instance sends NFS traffic to the EFS mount target.
3. The EFS Security Group allows NFS traffic on TCP port 2049 from `Private-App-SG`.
4. EFS provides access to the shared file system.
5. The application server can read and write files according to the configured permissions.

## **13. EBS vs EFS**

| **Feature** | **Amazon EBS** | **Amazon EFS** |
|---|---|---|
| Storage Type | Block Storage | File Storage |
| Access | Usually attached to an EC2 instance | Shared access by multiple instances |
| Protocol | Block device | NFS |
| Common Use | OS and application disks | Shared application files |
| Scaling | Volume capacity is configured and can be increased | Elastic file storage |
| Mounting | Linux filesystem mount | NFS/EFS mount |

## **14. Troubleshooting Scenarios**

### **Scenario 1: EFS Mount Failed**

**Possible Causes:**

- Incorrect EFS file system ID.
- EFS mount target is unavailable.
- Network connectivity issue.
- EFS Security Group does not allow NFS traffic.

**Solution:**

Check the EFS Security Group and mount target configuration.

### **Scenario 2: Connection Timed Out**

**Possible Causes:**

- TCP port 2049 is blocked.
- Incorrect Security Group rules.
- Network ACL rules are blocking traffic.
- EC2 instance cannot reach the EFS mount target.

**Solution:**

Verify that the EFS Security Group allows NFS traffic from `Private-App-SG`.

### **Scenario 3: Permission Denied**

**Possible Causes:**

- Incorrect Linux directory permissions.
- File ownership restrictions.
- EFS Access Point or file system permission configuration.

**Useful Command:**

```bash
ls -ld /mnt/efs
```

## **15. Security Best Practices**

- Allow NFS traffic only from authorized application Security Groups.
- Use encryption in transit when mounting EFS.
- Enable encryption at rest for sensitive data.
- Review Linux file permissions.
- Avoid unnecessary public network access.
- Monitor EFS performance and storage usage.

## **16. Limitations and Future Improvements**

Possible improvements include:

- Mounting the same EFS file system on multiple application servers.
- Configuring EFS Access Points.
- Reviewing lifecycle management policies.
- Monitoring EFS performance through CloudWatch.
- Testing shared file access between EC2 instances.
- Configuring persistent mounting after instance restart.

## **17. Conclusion**

Amazon EFS provides shared and scalable file storage for the Enterprise Multi-Tier Application.

In this project, EFS was configured inside `Enterprise-VPC`, access was controlled using an NFS Security Group rule on TCP port 2049, and the file system was mounted on an EC2 instance at `/mnt/efs`.

This practical demonstrates shared storage configuration, Linux filesystem mounting, network security, and AWS storage integration.
