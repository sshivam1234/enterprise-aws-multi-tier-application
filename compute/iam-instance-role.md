# **AWS IAM Role Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

AWS Identity and Access Management (IAM) controls access to AWS services and resources.

An IAM Role allows AWS services, such as EC2, to access other AWS services without storing permanent access keys on the instance.

In this project, an IAM Role named `Enterprise-EC2-S3-Role` is configured for the application EC2 server.

## **2. IAM Role Configuration**

| Property | Value |
|---|---|
| IAM Role Name | Enterprise-EC2-S3-Role |
| Trusted Service | EC2 |
| Attached Resource | Enterprise-App-Server-1 |
| AWS Region | Global IAM service |

## **3. Attached IAM Policies**

The following policies were observed attached to the IAM role.

| Policy Name | Purpose |
|---|---|
| AmazonS3FullAccess | Provides full access to Amazon S3 |
| CloudWatchAgentServerPolicy | Allows the CloudWatch Agent to publish monitoring data and interact with required CloudWatch services |

## **4. IAM Role Working**

The IAM Role provides temporary AWS credentials to the associated EC2 instance.

Working process:

1. Create an IAM Role with EC2 as the trusted service.
2. Attach the required IAM policies.
3. Attach the IAM Role to the EC2 instance.
4. EC2 obtains temporary credentials through the instance metadata service.
5. Applications and AWS CLI commands can use the permissions provided by the role.

## **5. IAM Role in This Project**

The application server uses the role:

`Enterprise-EC2-S3-Role`

The role supports AWS service access without requiring permanent access keys to be stored directly on the EC2 instance.

### **Example AWS CLI Commands**

Check the configured AWS identity:

```bash
aws sts get-caller-identity
```

List S3 buckets:

```bash
aws s3 ls
```

These commands can be used to verify the identity and test permitted S3 access from the EC2 instance.

## **6. Security Considerations**

- Prefer IAM Roles over permanent access keys on EC2.
- Follow the principle of least privilege.
- Avoid granting unnecessary permissions.
- Review attached policies regularly.
- Use specific S3 bucket and object permissions instead of broad access where possible.
- Require IMDSv2 for EC2 metadata access.

**Important:** `AmazonS3FullAccess` provides broad S3 permissions. For production environments, replace it with a policy limited to the required buckets and actions.

## **7. Troubleshooting Scenarios**

### **Scenario 1: AWS CLI Access Denied**

Possible causes:

- Required IAM policy is not attached.
- IAM Role is not attached to the EC2 instance.
- Policy does not allow the requested action.
- S3 bucket policy denies the request.

### **Scenario 2: EC2 Cannot Access S3**

Possible causes:

- Incorrect IAM Role configuration.
- Missing S3 permissions.
- Bucket policy restrictions.
- Network connectivity issue.

### **Scenario 3: CloudWatch Agent Cannot Publish Metrics**

Possible causes:

- CloudWatchAgentServerPolicy is missing.
- IAM Role is not attached correctly.
- CloudWatch Agent configuration is incomplete.
- Network connectivity issue.

## **8. Limitations and Future Improvements**

Possible improvements include:

- Replacing AmazonS3FullAccess with least-privilege permissions.
- Separating application and monitoring permissions.
- Reviewing IAM policies regularly.
- Monitoring IAM activity.
- Implementing more restrictive access controls.

## **9. Conclusion**

IAM Roles provide secure access to AWS services from EC2 instances without storing permanent access keys.

The project uses `Enterprise-EC2-S3-Role` with Amazon S3 and CloudWatch-related permissions to support application infrastructure operations.
