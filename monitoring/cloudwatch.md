# **Amazon CloudWatch Monitoring – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon CloudWatch is a monitoring and observability service provided by AWS.

It helps monitor AWS resources, collect metrics, create alarms, and track infrastructure performance.

In this project, Amazon CloudWatch was configured to monitor CPU utilization of an application EC2 instance and generate an alarm when CPU usage exceeded the configured threshold.

## **2. CloudWatch Alarm Configuration**

The following alarm was created in the project:

| Property | Configuration |
|---|---|
| Alarm Name | `Enterprise-App-Server-1-High-CPU` |
| Alarm Type | Metric alarm |
| Namespace | `AWS/EC2` |
| Instance Name | `Enterprise-App-Server-1` |
| Instance ID | `i-09c0262f61a730dab` |
| Metric Name | `CPUUtilization` |
| Statistic | Average |
| Threshold | CPUUtilization greater than 70% |
| Period | 5 minutes |
| Datapoints to Alarm | 1 out of 1 |
| Missing Data Treatment | Treat missing data as missing |
| Percentiles with Low Samples | Evaluate |
| Alarm State Observed | OK |
| Actions | Enabled |
| AWS Region | Mumbai (`ap-south-1`) |

## **3. Purpose of CPU Monitoring**

CPU utilization measures the percentage of allocated EC2 compute capacity currently in use.

Monitoring CPU utilization helps identify:
- High CPU usage.
- Application performance issues.
- Resource utilization problems.
- Potential infrastructure bottlenecks.

In this project, CPU utilization was monitored for `Enterprise-App-Server-1`.

## **4. Alarm Threshold Configuration**

The alarm condition is:

`CPUUtilization > 70%`

The alarm evaluates the Average CPU utilization over a 5-minute period.

It is configured with 1 out of 1 datapoints to alarm.

This means one evaluation datapoint breaching the threshold is sufficient to trigger the alarm.

## **5. CloudWatch Alarm State**

During the screenshot verification, the alarm status was:

<badge color="success">OK</badge>

The observed CPU utilization graph remained below the configured 70% threshold.

CloudWatch supports three main alarm states:

| State | Meaning |
|---|---|
| OK | Metric is within the configured threshold |
| ALARM | Metric has breached the configured threshold |
| INSUFFICIENT_DATA | Not enough metric data is available to determine the state |

## **6. Missing Data Treatment**

The alarm uses the following setting:

`Treat missing data as missing`

This means CloudWatch treats missing metric datapoints as missing rather than automatically considering them good or breaching.

## **7. Percentiles with Low Samples**

The configured setting is:

`Evaluate`

This setting allows CloudWatch to evaluate percentile statistics even when the sample count is low.

## **8. Amazon SNS Notification Integration**

Amazon Simple Notification Service (SNS) is used to send notifications when a CloudWatch alarm changes state.

The following SNS topic was selected:

| Property | Configuration |
|---|---|
| SNS Topic | `Enterprise-CloudWatch-Alerts` |
| Purpose | CloudWatch alarm notifications |
| Alarm Actions | Enabled |

The alarm description also confirms that `Enterprise-CloudWatch-Alerts` is selected as the SNS topic.

### **How SNS Integration Works**

1. CloudWatch monitors EC2 CPU utilization.
2. The alarm evaluates the metric against the 70% threshold.
3. If the alarm condition is met, the alarm enters the ALARM state.
4. CloudWatch triggers the configured SNS action.
5. SNS processes
