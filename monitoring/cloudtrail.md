# **AWS CloudTrail Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

AWS CloudTrail is a service that records and monitors activity within an AWS account.

It provides event history of actions performed through the AWS Management Console, AWS CLI, and AWS SDKs.

In this project, a CloudTrail trail named `Enterprise-CloudTrail` was created to record AWS activity and deliver log files to an Amazon S3 bucket.

## **2. CloudTrail Configuration**

The following configuration was verified in the AWS Console:

| Property | Configuration |
|---|---|
| Trail Name | `Enterprise-CloudTrail` |
| Trail Logging | Logging |
| Multi-Region Trail | Yes |
| Log File Validation | Enabled |
| Recursive Logging | Enabled |
| Log File SSE-KMS Encryption | Not enabled |
| Organization Trail | Not enabled |
| SNS Notification Delivery | Disabled |
| AWS Region | Mumbai (`ap-south-1`) |

## **3. CloudTrail S3 Log Destination**

CloudTrail delivers its log files to an Amazon S3 bucket.

### **Observed S3 Destination**

| Property | Value |
|---|---|
| S3 Bucket | `aws-cloudtrail-logs-646278323371-189ed15b` |
| Log Folder | `AWSLogs/646278323371` |

CloudTrail stores log files in the configured S3 destination.

These files can be used for auditing, security investigation, and reviewing AWS account activity.

## **4. Multi-Region Trail**

The Multi-Region Trail setting is enabled.

This allows the trail to record supported events across AWS Regions in the account rather than limiting logging to a single Region.

### **Benefits**

- Centralized activity logging.
- Visibility across multiple AWS Regions.
- Improved auditing.
- Helps investigate security-related activities.

## **5. Log File Validation**

Log File Validation is enabled in this project.

CloudTrail uses digest files to help verify the integrity of delivered log files.

### **Benefits**

- Helps identify modified log files.
- Supports log integrity verification.
- Improves auditing and security investigations.
- Helps verify the integrity of CloudTrail log delivery.

## **6. Recursive Logging**

The AWS Console showed Recursive Logging as Enabled.

This setting is documented as observed in the current CloudTrail configuration.

Its exact event-selection scope should be reviewed in the trail's event selector configuration before drawing conclusions about which events are included.

## **7. CloudTrail Logging Status**

The trail was actively logging when the screenshot was captured.

| Property | Observed Value |
|---|---|
| Trail Status | Logging |
| Last Log File Delivered | November 30, 2026, 09:08:04 (UTC+05:30) |
| Last File Validation Delivered | November 30, 2026, 09:05:12 (UTC+05:30) |

These timestamps confirm that CloudTrail log files and validation files had recently been delivered at the time of verification.

## **8. SNS Notification Configuration**

SNS notification delivery was disabled in the CloudTrail configuration.

| Property | Status |
|---|---|
| SNS Notification Delivery | Disabled |
| Last SNS Notification | Not available |

CloudTrail can integrate with SNS to send notifications when new log files are delivered, when this feature is configured.

**Note:** The project uses a separate SNS topic for CloudWatch alarm notifications. CloudTrail SNS notification delivery is currently disabled.

## **9. Create a CloudTrail Trail**

### **Steps**

1. Open the AWS Management Console.
2. Search for AWS CloudTrail.
3. Navigate to **Trails**.
4. Click **Create trail**.
5. Enter the trail name.
6. Select an S3 bucket for log storage.
7. Configure the required logging settings.
8. Enable Multi-Region logging if required.
9. Enable Log File Validation.
10. Review the configuration.
11. Create the trail.

## **10. How CloudTrail Works**

1. An AWS user or service performs an action.
2. CloudTrail records supported API activity as events.
3. The configured trail collects the selected events.
4. CloudTrail delivers log files to the configured S3 bucket.
5. Administrators can review the logs for auditing and investigation.

## **11. CloudTrail vs CloudWatch**

| Feature | CloudTrail | CloudWatch |
