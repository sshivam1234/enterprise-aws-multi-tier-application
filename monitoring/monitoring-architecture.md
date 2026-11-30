# **AWS Monitoring Architecture – Enterprise Multi-Tier Application**

## **1. Overview**

Monitoring and logging are important parts of the Enterprise Multi-Tier Application.

AWS CloudWatch is used to monitor EC2 performance metrics and generate alarms when CPU utilization exceeds the configured threshold.

Amazon SNS is integrated with CloudWatch to deliver alarm notifications through a confirmed email subscription.

AWS CloudTrail records supported AWS account activities and delivers audit log files to Amazon S3.

## **2. Monitoring Architecture Diagram**

The following diagram represents the monitoring and logging architecture implemented in this project.

```mermaid
flowchart TD
    A["Enterprise-App-Server-1<br/>EC2 Instance"] --> B["Amazon CloudWatch<br/>CPUUtilization Metric"]
    B --> C{"CPU Utilization<br/>Greater than 70%?"}
    C -->|Yes| D["CloudWatch Alarm<br/>Enterprise-App-Server-1-High-CPU"]
    C -->|No| E["Alarm State: OK"]
    D --> F["Amazon SNS<br/>Enterprise-CloudWatch-Alerts"]
    F --> G["Confirmed Email Subscription"]

    H["AWS Account Activity"] --> I["AWS CloudTrail<br/>Enterprise-CloudTrail"]
    I --> J["Amazon S3<br/>CloudTrail Audit Logs"]

    style E fill:#d1fae5,stroke:#059669,color:#065f46
    style G fill:#dbeafe,stroke:#2563eb,color:#1e40af
    style J fill:#dbeafe,stroke:#2563eb,color:#1e40af
```

## **3. AWS Services Used**

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Runs the application server |
| Amazon CloudWatch | Collects and monitors EC2 metrics |
| CloudWatch Alarm | Detects high CPU utilization |
| Amazon SNS | Sends alarm notifications |
| Email Subscription | Receives SNS notifications |
| AWS CloudTrail | Records AWS account activity |
| Amazon S3 | Stores CloudTrail audit logs |

## **4. EC2 Monitoring Configuration**

The application EC2 instance monitored by CloudWatch is:

| Property | Configuration |
|---|---|
| Instance Name | `Enterprise-App-Server-1` |
| Instance ID | `i-09c0262f61a730dab` |
| Metric Namespace | `AWS/EC2` |
| Metric Name | `CPUUtilization` |
| Statistic | Average |

CloudWatch collects EC2 CPU utilization metrics and evaluates them against the configured alarm threshold.

## **5. CloudWatch Alarm Configuration**

The following alarm was configured:

| Property | Value |
|---|---|
| Alarm Name | `Enterprise-App-Server-1-High-CPU` |
| Metric | CPUUtilization |
| Threshold | Greater than 70% |
| Period | 5 minutes |
| Datapoints to Alarm | 1 out of 1 |
| Alarm Actions | Enabled |
| Observed State | OK |

The alarm enters the ALARM state when the configured threshold condition is met.

## **6. SNS Notification Configuration**

The CloudWatch alarm uses the following SNS topic:

| Property | Configuration |
|---|---|
| Topic Name | `Enterprise-CloudWatch-Alerts` |
| Topic Type | Standard |
| Protocol | EMAIL |
| Subscriptions | 1 |
| Subscription Status | Confirmed |

The email address is intentionally excluded from this documentation for privacy.

### **Notification Workflow**

1. CloudWatch monitors CPU utilization.
2. The alarm evaluates the CPU threshold.
3. When the threshold is breached, the alarm enters the ALARM state.
4. CloudWatch triggers its configured SNS action.
5. SNS publishes the notification to the confirmed email subscription.

Actual alarm-triggered email delivery has not been independently tested.

## **7. CloudTrail Audit Logging Configuration**

CloudTrail is configured separately from the CloudWatch alarm workflow.

| Property | Configuration |
|---|---|
| Trail Name | `Enterprise-CloudTrail` |
| Logging Status | Logging |
| Multi-Region Trail | Yes |
| Log File Validation | Enabled |
| Recursive Logging | Enabled |
| SNS Notification Delivery | Disabled |
| SSE-KMS Encryption | Not enabled |
| Log Destination | Amazon S3 |

CloudTrail records supported AWS account activity and delivers audit logs to the configured S3 bucket.

## **8. CloudTrail Log Storage**

The CloudTrail S3 destination is:

`aws-cloudtrail-logs-646278323371-189ed15b`

Log folder:

`AWSLogs/646278323371`

The S3 bucket provides centralized storage for CloudTrail audit log files.

## **9. Monitoring Workflow**

### **EC2 and CloudWatch**

1. The application EC2 instance generates performance metrics.
2. CloudWatch collects CPU utilization data.
3. The CloudWatch alarm evaluates the Average CPU utilization.
4. If CPU utilization exceeds 70% under the configured evaluation settings, the alarm enters the ALARM state.

### **CloudWatch and SNS**

1. The CloudWatch alarm triggers its configured action.
2. SNS receives the published notification.
3. SNS delivers the notification to the confirmed email subscription.

### **CloudTrail and S3**

1. AWS users and services perform supported account activities.
2. CloudTrail records the selected events.
3. CloudTrail delivers log files to the configured S3 bucket.
4. Administrators can review the audit logs when required.

## **10. CloudWatch vs CloudTrail**

| Feature | CloudWatch | CloudTrail |
|---|---|---|
| Main Purpose | Monitoring and observability | Auditing and activity tracking |
| Monitors | Metrics and logs | AWS API activity and events |
| Project Example | EC2 CPU utilization | AWS account activity |
| Output | Metrics, alarms, logs | Audit log files |
| Integration | SNS alarm notifications | S3 log storage |

## **11. Troubleshooting Scenarios**

### **Scenario 1: CloudWatch Alarm Does Not Trigger**

Possible causes:

- CPU utilization has not exceeded 70%.
- Incorrect metric selection.
- Incorrect evaluation period.
- Alarm configuration issue.

**Solution:** Verify the metric, statistic, threshold, and evaluation settings.

### **Scenario 2: SNS Notification Not Received**

Possible causes:

- SNS subscription is not confirmed.
- CloudWatch alarm action is disabled.
- Incorrect SNS topic selected.
- Notification delivery issue.

**Solution:** Verify the SNS topic, subscription status, and alarm actions.

### **Scenario 3: CloudTrail Logs Not Appearing in S3**

Possible causes:

- Trail logging is stopped.
- Incorrect S3 bucket destination.
- S3 bucket permission issue.
- Log delivery delay.

**Solution:** Check CloudTrail logging status, S3 destination, and last log delivery time.

## **12. Security Best Practices**

- Restrict access to CloudWatch alarms and dashboards.
- Use IAM roles for AWS service access.
- Protect SNS topic permissions.
- Keep subscriber information private.
- Restrict access to CloudTrail S3 logs.
- Enable CloudTrail Log File Validation.
- Review audit logs regularly.
- Protect monitoring and logging configurations from unauthorized changes.

## **13. Limitations and Future Improvements**

Possible improvements include:

- Completing CloudWatch Agent configuration.
- Adding memory and disk utilization monitoring.
- Creating CloudWatch dashboards.
- Testing actual SNS alarm notification delivery.
- Reviewing CloudTrail event selectors.
- Reviewing S3 encryption settings for audit logs.
- Considering CloudTrail SNS notification delivery if required.
- Integrating monitoring with an incident management solution.

## **14. Conclusion**

The Enterprise Multi-Tier Application uses Amazon CloudWatch, Amazon SNS, AWS CloudTrail, and Amazon S3 for monitoring, alerting, and auditing.

CloudWatch monitors EC2 CPU utilization and triggers SNS notifications when the configured threshold is breached.

CloudTrail independently records supported AWS account activities and stores audit logs in Amazon S3.

This architecture demonstrates AWS infrastructure monitoring, alerting, centralized audit logging, and security visibility.
