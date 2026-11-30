# **Amazon CloudWatch Monitoring – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon CloudWatch is a monitoring and observability service provided by AWS.

It helps monitor AWS resources, collect metrics, create alarms, and track application performance.

In this project, Amazon CloudWatch was used to monitor the CPU utilization of an application EC2 instance and generate an alarm when CPU usage exceeded the configured threshold.

## **2. Purpose of CloudWatch**

CloudWatch helps administrators:

- Monitor EC2 instance performance.
- Collect CPU utilization metrics.
- Create monitoring alarms.
- Identify performance issues.
- Receive notifications through Amazon SNS.
- Monitor AWS infrastructure.

## **3. CloudWatch Configuration**

The following CloudWatch alarm was configured:

| Property | Configuration |
|---|---|
| Alarm Name | `Enterprise-App-Server-1-High-CPU` |
| Monitored Resource | Enterprise-App-Server-1 |
| Metric | CPUUtilization |
| Threshold | Greater than 70% |
| Period | 5 minutes |
| Evaluation Datapoints | 1 |
| Alarm Status Observed | OK |
| AWS Region | Mumbai (`ap-south-1`) |

## **4. CPU Utilization Monitoring**

CPUUtilization is an EC2 metric that measures the percentage of allocated EC2 compute units currently in use.

In this project, CPU utilization was monitored to identify high CPU usage on the application server.

### **Alarm Condition**

The alarm was configured to enter the In Alarm state when CPU utilization exceeded 70% for the configured evaluation period.

| Condition | Action |
|---|---|
| CPU Utilization greater than 70% | Alarm enters In Alarm state |
| Threshold condition no longer met | Alarm can return to OK |
| Insufficient metric data | Alarm may enter Insufficient Data state |

## **5. Create a CloudWatch Alarm**

### **Steps**

1. Open the AWS Management Console.
2. Search for Amazon CloudWatch.
3. Navigate to **Alarms → All alarms**.
4. Click **Create alarm**.
5. Select the metric.
6. Choose EC2 metrics.
7. Select the application EC2 instance.
8. Select `CPUUtilization`.
9. Configure the threshold as greater than 70%.
10. Set the period to 5 minutes.
11. Configure evaluation datapoints to 1.
12. Configure the notification action.
13. Enter the alarm name.
14. Review and create the alarm.

## **6. CloudWatch Alarm States**

CloudWatch alarms have three main states:

| State | Meaning |
|---|---|
| OK | Metric is within the configured threshold |
| ALARM | Metric has breached the configured threshold |
| INSUFFICIENT_DATA | Not enough metric data is available to determine the state |

The `Enterprise-App-Server-1-High-CPU` alarm was observed in the OK state during project verification.

## **7. Amazon SNS Notification Integration**

Amazon Simple Notification Service (SNS) is used to send notifications when a CloudWatch alarm changes state.

The following SNS topic was configured:

| Property | Configuration |
|---|---|
| SNS Topic Name | `Enterprise-CloudWatch-Alerts` |
| Purpose | CloudWatch alarm notifications |
| Notification Trigger | When the alarm enters In Alarm state |

### **How SNS Integration Works**

1. CloudWatch monitors the EC2 CPU utilization metric.
2. CPU utilization is evaluated against the configured threshold.
3. If the threshold is breached, the alarm enters the In Alarm state.
4. CloudWatch triggers the configured SNS action.
5. SNS processes the notification for its configured subscribers.

**Note:** An SNS topic and alarm action were configured. Successful delivery to an email or other subscriber should be verified separately.

## **8. CloudWatch Agent**

The CloudWatch Agent can collect additional system-level metrics and logs from EC2 instances.

Examples include:

- Memory utilization.
- Disk utilization.
- Log files.
- Additional system metrics.

In this project, CloudWatch Agent installation and configuration were started, but the setup was not completed or verified.

The IAM role `Enterprise-EC2-S3-Role` includes the `CloudWatchAgentServerPolicy` policy.

### **Future Configuration**

The following tasks can be completed in a future improvement:

1. Install the CloudWatch Agent.
2. Configure the required metrics.
3. Configure log collection.
4. Start and verify the CloudWatch Agent service.
5. Create additional alarms for memory and disk utilization.

## **9. CloudWatch Monitoring Workflow**

The project monitoring workflow:

1. EC2 generates performance metrics.
2. CloudWatch collects EC2 metrics.
3. The CPU alarm evaluates the CPUUtilization metric.
4. The alarm checks whether CPU usage exceeds 70%.
5. If the threshold is breached, the alarm changes to In Alarm.
6. The configured SNS action sends a notification through the SNS topic.

## **10. Troubleshooting Scenarios**

### **Scenario 1: CloudWatch Alarm Shows Insufficient Data**

Possible causes:

- Metric data is not available.
- Incorrect instance or metric selected.
- EC2 instance has recently started.
- Monitoring data has not yet arrived.

**Solution:** Verify the selected EC2 instance, metric, region, and monitoring data.

### **Scenario 2: Alarm Does Not Trigger**

Possible causes:

- CPU utilization has not crossed the threshold.
- Incorrect threshold configuration.
- Incorrect evaluation period.
- Alarm configuration issue.

**Solution:** Review the alarm metric, threshold, period, and evaluation settings.

### **Scenario 3: SNS Notification Not Received**

Possible causes:

- Incorrect SNS topic selected.
- No subscriber configured.
- Email subscription is not confirmed.
- SNS notification delivery issue.

**Solution:** Verify the SNS topic, subscription status, and CloudWatch alarm action.

## **11. Security Best Practices**

- Use IAM roles for CloudWatch access from EC2.
- Restrict permissions to required monitoring operations.
- Avoid exposing sensitive information in logs.
- Review alarm actions regularly.
- Monitor important infrastructure metrics.
- Protect access to CloudWatch dashboards and logs.
- Configure notifications for important infrastructure events.

## **12. Limitations and Future Improvements**

Possible improvements include:

- Completing CloudWatch Agent configuration.
- Monitoring memory and disk utilization.
- Creating CloudWatch dashboards.
- Configuring additional application monitoring.
- Verifying SNS notification delivery.
- Creating alarms for network and storage metrics.
- Integrating monitoring with an incident management process.

## **13. Conclusion**

Amazon CloudWatch provides monitoring and alerting capabilities for AWS infrastructure.

In this project, a CPU utilization alarm named `Enterprise-App-Server-1-High-CPU` was configured with a threshold greater than 70%, a 5-minute period, and one evaluation datapoint.

The alarm was observed in the OK state, and the SNS topic `Enterprise-CloudWatch-Alerts` was configured as its notification destination.

This implementation demonstrates EC2 metric monitoring, alarm configuration, and SNS notification integration in AWS.
