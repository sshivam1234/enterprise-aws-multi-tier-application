# **AWS AMI and Launch Template Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon Machine Image (AMI) provides the information required to launch an EC2 instance.

An EC2 Launch Template defines the configuration used when launching EC2 instances.

In this project, a custom AMI named `Enterprise-App-AMIx` is used with the Launch Template `Enterprise-App-LT` to launch application instances through the Auto Scaling Group.

## **2. Original AMI**

The original application server is associated with the source AMI used in the custom AMI configuration.

| **Property** | **Value** |
|---|---|
| Source Instance | Enterprise-App-Server-1 |
| Source Instance ID | `i-09c0262f61a730dab` |
| Source AMI ID | `ami-0593d733c2fc5bd2e` |
| AWS Region | `ap-south-1` |

## **3. Custom AMI Configuration**

A custom AMI named `Enterprise-App-AMIx` is configured using the original AMI as its source.

### **AMI Details**

| **Property** | **Value** |
|---|---|
| AMI Name | Enterprise-App-AMIx |
| AMI ID | `ami-0ac8dbd95de65d8be` |
| Source AMI ID | `ami-0593d733c2fc5bd2e` |
| Status | Available |
| Platform | Linux/UNIX |
| Architecture | x86_64 |
| Root Device Type | EBS |
| Root Device Name | `/dev/xvda` |
| Region | `ap-south-1` |

### **Purpose of Custom AMI**

- Provides a reusable machine image.
- Helps maintain a consistent application server configuration.
- Allows Auto Scaling to launch instances using the selected AMI.
- Reduces the need to configure each new instance from scratch.

## **4. AMI Creation Workflow**

The following represents the project's AMI workflow:

1. Launch and configure the original application EC2 instance.
2. Use the original application server's associated AMI as the source.
3. Create a custom AMI named `Enterprise-App-AMIx`.
4. Wait until the custom AMI status becomes Available.
5. Select the custom AMI while creating the Launch Template.
6. Associate the Launch Template with the Auto Scaling Group.

**Note:** The source AMI relationship is documented from the available configuration details. The exact AMI creation procedure should be verified from the AWS Console history if step-by-step evidence is required.

## **5. Launch Template Configuration**

A Launch Template stores the configuration required to launch EC2 instances.

### **Launch Template Details**

| **Property** | **Value** |
|---|---|
| Name | Enterprise-App-LT |
| Launch Template ID | `lt-06a52b6c0f23e2c2b` |
| Description | Launch template for Enterprise application |
| Default Version | 1 |
| AMI | `ami-0ac8dbd95de65d8be` |
| Instance Type | `t3.micro` |
| Key Pair | AutoScaling-Key |
| Security Group | Private-App-SG |
| Security Group ID | `sg-0cee2f88a8c62b6b1` |

## **6. Launch Template Components**

### **6.1 AMI Selection**

The custom AMI `Enterprise-App-AMIx` is selected as the machine image.

It provides the image configuration used when launching application instances.

### **6.2 Instance Type**

The selected instance type is `t3.micro`.

### **6.3 Key Pair**

The Launch Template uses the key pair:

`AutoScaling-Key`

It is used for SSH authentication when connecting to instances, subject to network and Security Group permissions.

### **6.4 Security Group**

The Launch Template uses:

`Private-App-SG`

This Security Group controls inbound and outbound traffic for application instances.

## **7. Auto Scaling Group Integration**

The Launch Template is associated with the Auto Scaling Group `Enterprise-ASG`.

### **Integration Details**

| **Property** | **Value** |
|---|---|
| Auto Scaling Group | Enterprise-ASG |
| Launch Template | Enterprise-App-LT |
| Launch Template ID | `lt-06a52b6c0f23e2c2b` |
| Launch Template Version | 1 |
| Custom AMI | Enterprise-App-AMIx |
| Instance Type | `t3.micro` |

### **Working**

1. The Auto Scaling Group references the Launch Template.
2. The Launch Template specifies the custom AMI and instance configuration.
3. Auto Scaling uses this configuration when launching instances.
4. New instances are created using the selected AMI.
5. The Auto Scaling Group manages instance capacity and health.

## **8. AMI and Launch Template Relationship**

The project follows this relationship:

**Original Application Server**

`Enterprise-App-Server-1`

↓

**Original AMI**

`ami-0593d733c2fc5bd2e`

↓

**Custom AMI**

`Enterprise-App-AMIx`

↓

**Launch Template**

`Enterprise-App-LT`

↓

**Auto Scaling Group**

`Enterprise-ASG`

↓

**Application EC2 Instances**

## **9. Troubleshooting Scenarios**

### **Scenario 1: Custom AMI Is Not Available**

Possible causes:

- AMI creation is still in progress.
- Source instance or storage configuration issue.
- AMI creation failed.

**Troubleshooting Steps:**

- Check the AMI status in the EC2 console.
- Review the AMI creation status.
- Verify the source AMI and associated storage configuration.

### **Scenario 2: Launch Template Cannot Launch an Instance**

Possible causes:

- Incorrect AMI selection.
- Invalid instance configuration.
- Incorrect Security Group.
- Key pair configuration issue.
- Insufficient EC2 capacity or service quota restrictions.

**Troubleshooting Steps:**

- Verify the Launch Template configuration.
- Confirm the selected AMI is available.
- Check the instance type and Security Group.
- Review Auto Scaling Activity History.

### **Scenario 3: Auto Scaling Instance Launch Fails**

Possible causes:

- Launch Template configuration issue.
- AMI unavailable.
- Incorrect subnet or network configuration.
- Instance type capacity unavailable.

**Troubleshooting Steps:**

- Review Auto Scaling Activity History.
- Check EC2 launch failure messages.
- Verify subnet and Security Group settings.
- Review the selected Launch Template version.

## **10. Security Considerations**

- Use trusted AMIs.
- Keep application images updated.
- Avoid including passwords, access keys, or other secrets in AMIs.
- Restrict access to AMI sharing and permissions.
- Use appropriate Security Groups.
- Review Launch Template versions before updating the Auto Scaling Group.
- Follow least-privilege IAM practices.

## **11. Limitations and Future Improvements**

Possible improvements include:

- Creating updated AMI versions after application changes.
- Maintaining documented AMI version history.
- Testing new AMIs before production deployment.
- Reviewing Launch Template versions.
- Automating AMI creation and deployment.
- Implementing an automated image-building pipeline.

## **12. Conclusion**

The project uses a custom AMI and Launch Template to provide a consistent configuration for application EC2 instances.

The custom AMI `Enterprise-App-AMIx` is referenced by `Enterprise-App-LT`, which is integrated with `Enterprise-ASG`.

This demonstrates reusable machine images, standardized instance provisioning, and integration with EC2 Auto Scaling.
