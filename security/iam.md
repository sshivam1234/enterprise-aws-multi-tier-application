# **AWS IAM Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

AWS Identity and Access Management (IAM) is a service used to manage access to AWS resources securely.

IAM controls who can access AWS services and what actions they can perform.

In this project, an IAM role was created for an EC2 application server to provide access to AWS services without storing long-term access keys on the instance.

## **2. What is AWS IAM?**

AWS IAM helps manage authentication and authorization.

- Authentication verifies the identity of a user or service.
- Authorization determines which actions the identity can perform.

IAM provides the following components:

| **Component** | **Description** |
|---|---|
| IAM User | Represents an individual identity |
| IAM Group | Organizes IAM users |
| IAM Role | Provides temporary permissions to trusted entities |
| IAM Policy | Defines allowed or denied actions |

## **3. IAM Role Configuration**

The following IAM role was created for the project:

| **Property** | **Configuration** |
|---|---|
| Role Name | `Enterprise-EC2-S3-Role` |
| Trusted Entity | AWS EC2 |
| Purpose | Provide AWS service access to EC2 |
| Attached Instance | `Enterprise-App-Server-1` |

The role allows the EC2 instance to obtain temporary credentials for accessing authorized AWS services.

## **4. IAM Policies Attached**

The following managed policies were observed attached to the role:

| **Policy Name** | **Purpose** |
|---|---|
| AmazonS3FullAccess | Provides broad access to Amazon S3 |
| CloudWatchAgentServerPolicy | Provides permissions used by the CloudWatch Agent |

### **AmazonS3FullAccess**

This policy provides broad permissions to access Amazon S3 resources.

It can allow operations such as:

- Listing S3 buckets.
- Uploading objects.
- Downloading objects.
- Deleting objects.
- Managing S3 resources.

**Security consideration:** This policy is broader than required for many applications. A production environment should use a custom least-privilege policy that grants access only to the required bucket and actions.

### **CloudWatchAgentServerPolicy**

This policy provides permissions required by the CloudWatch Agent for supported monitoring operations.

The policy was attached to the IAM role. However, successful installation and running configuration of the CloudWatch Agent were not verified in this project.

## **5. Attach IAM Role to EC2**

### **Steps**

1. Open the AWS Management Console.
2. Navigate to EC2.
3. Select Instances.
4. Select `Enterprise-App-Server-1`.
5. Choose **Actions → Security → Modify IAM role**.
6. Select `Enterprise-EC2-S3-Role`.
7. Update the IAM role.

The IAM role is then available to the EC2 instance through its instance metadata credentials.

## **6. How IAM Role Works with EC2**

1. An EC2 instance is launched with an IAM role.
2. EC2 obtains temporary security credentials for the role.
3. Applications running on the instance can use these credentials.
4. AWS checks the role's attached permissions.
5. If the requested action is allowed, the operation is performed.

This avoids storing permanent AWS access keys directly on the EC2 instance.

## **7. Verify IAM Role from EC2**

Use AWS CLI to check the identity associated with the EC2 instance.

```bash
aws sts get-caller-identity
```

This command displays the AWS account and identity information associated with the active credentials.

To test S3 access:

```bash
aws s3 ls
```

The command lists buckets accessible to the current IAM identity, subject to its permissions and bucket policies.

## **8. IAM Role vs IAM User**

| **IAM Role** | **IAM User** |
|---|---|
| Used by trusted entities such as EC2 | Represents an identity |
| Provides temporary credentials | Can have long-term credentials |
| Can be assumed by authorized services | Can be used for direct access |
| Suitable for EC2 service access | Used for individual or application identities where appropriate |

## **9. IAM Security Best Practices**

- Follow the principle of least privilege.
- Avoid attaching unnecessary managed policies.
- Use IAM roles for EC2 applications.
- Avoid storing long-term access keys on EC2.
- Review IAM permissions regularly.
- Use strong authentication for human users.
- Monitor important IAM activity.
- Remove unused roles and policies.

## **10. Troubleshooting Scenarios**

### **Scenario 1: EC2 Cannot Access S3**

**Possible Causes:**

- IAM role is not attached to EC2.
- S3 permissions are missing.
- Bucket policy denies access.
- The wrong AWS identity is being used.

**Check the current identity:**

```bash
aws sts get-caller-identity
```

**Test S3 access:**

```bash
aws s3 ls
```

### **Scenario 2: Access Denied Error**

**Possible Causes:**

- Required IAM action is not allowed.
- An explicit deny exists in an IAM policy.
- Bucket policy restricts access.
- AWS Organizations or other permission controls restrict the action.

**Solution:**

Review the IAM role, attached policies, and bucket policy.

### **Scenario 3: IAM Role Not Available on EC2**

**Possible Causes:**

- IAM role is not attached to the instance.
- Incorrect IAM role was selected.
- Instance profile configuration is missing.

**Solution:**

1. Open the EC2 Console.
2. Select the application instance.
3. Review the IAM role under Security details.
4. Attach the correct IAM role if required.
5. Verify the identity using AWS CLI.

## **11. Project Configuration Notes**

- `Enterprise-EC2-S3-Role` was attached to `Enterprise-App-Server-1`.
- `AmazonS3FullAccess` and `CloudWatchAgentServerPolicy` were attached to the role.
- CloudWatch Agent installation and running status were not verified.
- IAM role attachment to Auto Scaling instances was not confirmed.
- S3 access from the application EC2 instance should be tested separately.

## **12. Limitations and Future Improvements**

Possible improvements include:

- Replacing broad S3 permissions with a custom least-privilege policy.
- Testing S3 upload and download operations from EC2.
- Configuring and verifying the CloudWatch Agent.
- Reviewing IAM role permissions regularly.
- Verifying IAM role attachment to Auto Scaling instances.
- Enabling additional monitoring for IAM activities.

## **13. Conclusion**

AWS IAM provides secure identity and access management for AWS resources.

In this project, an IAM role named `Enterprise-EC2-S3-Role` was created and attached to `Enterprise-App-Server-1`.

The role uses AmazonS3FullAccess and CloudWatchAgentServerPolicy managed policies.

This practical demonstrates IAM roles, managed policies, EC2 role integration, temporary credentials, and AWS access management.
