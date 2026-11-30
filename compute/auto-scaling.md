# **AWS Auto Scaling Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon EC2 Auto Scaling automatically manages the number of EC2 instances based on configured capacity requirements and scaling policies.

It helps maintain the required number of instances and supports scaling within configured capacity limits.

In this project, an Auto Scaling Group named `Enterprise-ASG` is configured to manage application instances using a custom Launch Template.

## **2. Auto Scaling Group Configuration**

### **Enterprise-ASG Details**

| **Property** | **Value** |
|---|---|
| Auto Scaling Group Name | Enterprise-ASG |
| AWS Region | `ap-south-1` |
| Desired Capacity | 1 |
| Minimum Capacity | 1 |
| Maximum Capacity | 2 |
| Capacity Type | Number of instances |
| Instance Type | `t3.micro` |
| Launch Template | Enterprise-App-LT |
| Launch Template Version | 1 |

## **3. Capacity Configuration**

Auto Scaling Group capacity is controlled using three important settings.

### **Minimum Capacity**

Minimum capacity defines the lowest number of EC2 instances that the Auto Scaling Group should maintain.

**Configured Value:** 1

### **Desired Capacity**

Desired capacity defines the target number of EC2 instances that the Auto Scaling Group attempts to maintain.

**Configured Value:** 1

### **Maximum Capacity**

Maximum capacity defines the highest number of EC2 instances that the Auto Scaling Group can launch.

**Configured Value:** 2

### **Capacity Summary**

| **Capacity Type** | **Value** |
|---|---:|
| Minimum | 1 |
| Desired | 1 |
| Maximum | 2 |

## **4. Launch Template Integration**

The Auto Scaling Group uses a Launch Template named `Enterprise-App-LT`.

### **Launch Template Details**

| **Property** | **Value** |
|---|---|
| Name | Enterprise-App-LT |
| Launch Template ID | `lt-06a52b6c0f23e2c2b` |
| Default Version | 1 |
| AMI | `ami-0ac8dbd95de65d8be` |
| Instance Type | `t3.micro` |
| Key Pair | AutoScaling-Key |
| Security Group | Private-App-SG |

### **Purpose**

- Defines the EC2 instance configuration.
- Uses a custom application AMI.
- Specifies the instance type and key pair.
- Associates the application Security Group.
- Provides a consistent configuration for new instances.

## **5. Custom AMI Integration**

The project uses a custom AMI named `Enterprise-App-AMIx`.

| **Property** | **Value** |
|---|---|
| AMI Name | Enterprise-App-AMIx |
| AMI ID | `ami-0ac8dbd95de65d8be` |
| Source AMI ID | `ami-0593d733c2fc5bd2e` |
| Status | Available |
| Platform | Linux/UNIX |

The custom AMI is referenced by the Launch Template. This allows Auto Scaling to launch application instances using the selected machine image.

## **6. Auto Scaling Instance Management**

The Auto Scaling Group manages EC2 instances according to its configured capacity and health status.

### **Observed Instance Status**

During the captured AWS Console session, the following instances were displayed:

| **Instance ID** | **Lifecycle** | **Health Status** |
|---|---|---|
| `i-073193e0704841700` | InService | Healthy |
| `i-0d9e566f0bb784559` | Terminating | Unhealthy |

These are historical observations from the captured console session and do not represent the current instance status.

### **Instance Lifecycle**

**InService:**

An instance in the InService state is part of the active Auto Scaling Group capacity.

**Terminating:**

An instance in the Terminating state is being removed from the Auto Scaling Group.

**Unhealthy:**

An unhealthy instance has failed a configured health check or has been marked unhealthy by the Auto Scaling system.

## **7. Auto Scaling Working**

The basic Auto Scaling workflow is:

1. The Auto Scaling Group uses the configured Launch Template.
2. The Launch Template provides the AMI, instance type, key pair, and Security Group.
3. Auto Scaling launches EC2 instances when required.
4. Instance health is monitored according to the configured health checks.
5. Unhealthy instances can be replaced according to Auto Scaling configuration.
6. The group attempts to maintain its desired capacity within the configured minimum and maximum limits.

## **8. Availability Zone Configuration**

The captured Auto Scaling instance details show the Availability Zone `ap-south-1a`.

The overall VPC architecture contains two Availability Zones:

- `ap-south-1a`
- `ap-south-1b`

The Auto Scaling Group subnet configuration should be reviewed separately before claiming that application instances are distributed across both Availability Zones.

## **9. Scaling Policies**

Amazon EC2 Auto Scaling supports different scaling policies, such as:

- Target Tracking Scaling
- Step Scaling
- Simple Scaling
- Scheduled Scaling

These policies can adjust the number of instances according to application demand, monitoring metrics, or scheduled requirements.

**Project Note:** The exact scaling policy configuration has not been verified. This documentation describes the available policy types without claiming that a particular policy is configured.

## **10. Monitoring and Health Management**

Auto Scaling helps maintain application capacity by monitoring the health of managed instances.

Important monitoring considerations:

- Review instance health status.
- Monitor EC2 status checks.
- Review Auto Scaling Activity History.
- Monitor CPU utilization using CloudWatch.
- Investigate unhealthy instance termination events.

## **11. Troubleshooting Scenarios**

### **Scenario 1: Auto Scaling Instance Is Unhealthy**

Possible causes:

- EC2 status check failure.
- Application startup failure.
- Incorrect AMI configuration.
- Insufficient instance resources.
- Health check failure.

### **Scenario 2: Auto Scaling Is Not Launching Instances**

Possible causes:

- Incorrect Launch Template configuration.
- Invalid AMI.
- Insufficient EC2 capacity.
- Service quota restrictions.
- Incorrect subnet or Security Group configuration.

### **Scenario 3: Instance Is Continuously Terminating**

Possible causes:

- Failed health checks.
- Application initialization problems.
- Incorrect instance configuration.
- Repeated EC2 status check failures.

### **Troubleshooting Steps**

1. Check Auto Scaling Activity History.
2. Review EC2 instance status checks.
3. Verify the Launch Template.
4. Check the AMI configuration.
5. Review Security Groups and subnet settings.
6. Check CloudWatch metrics and logs.

## **12. Security Considerations**

- Use private subnets for application instances.
- Use Security Groups to control application traffic.
- Use IAM roles instead of storing AWS access keys.
- Require IMDSv2.
- Use trusted and updated AMIs.
- Follow the principle of least privilege.
- Monitor instance health and scaling activities.

## **13. Limitations and Future Improvements**

Possible improvements include:

- Configuring CPU-based Target Tracking Scaling.
- Distributing instances across multiple Availability Zones.
- Reviewing health check configuration.
- Implementing application-level health checks.
- Monitoring scaling activities using CloudWatch.
- Testing scale-out and scale-in scenarios.

## **14. Conclusion**

Amazon EC2 Auto Scaling provides automated EC2 instance management for the Enterprise Multi-Tier Application.

The project uses `Enterprise-ASG` with a minimum capacity of 1, desired capacity of 1, and maximum capacity of 2.

The group uses the `Enterprise-App-LT` Launch Template and custom `Enterprise-App-AMIx` image to provide a consistent application instance configuration.

This demonstrates practical understanding of EC2 instance management, capacity configuration, Launch Templates, and Auto Scaling concepts.
