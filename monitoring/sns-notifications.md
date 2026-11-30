# **Amazon SNS Notification Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon Simple Notification Service (SNS) is a fully managed messaging service provided by AWS.

It allows applications and AWS services to send notifications to subscribers through different communication protocols.

In this project, Amazon SNS was integrated with Amazon CloudWatch to receive notifications when the application EC2 CPU alarm enters the ALARM state.

## **2. SNS Topic Configuration**

The following SNS topic was created:

| Property | Configuration |
|---|---|
| Topic Name | `Enterprise-CloudWatch-Alerts` |
| Topic Type | Standard |
| AWS Region | Mumbai (`ap-south-1`) |
| Display Name | Not configured |
| Maximum Message Size | 256 KiB |
| Subscriptions | 1 |
| Topic Owner | AWS Account |

## **3. SNS Subscription Configuration**

One email subscription was configured for the SNS topic.

| Property | Configuration |
|---|---|
| Protocol | EMAIL |
| Endpoint | Hidden for privacy |
| Subscription Status | Confirmed |
| Number of Subscriptions | 1 |

**Privacy Note:** The subscriber's email address is intentionally excluded from this documentation.

### **Subscription Status**

<badge color="success">Confirmed</badge>

The subscription status was shown as Confirmed in the AWS Console screenshot.

This indicates that the email subscription confirmation was completed.

## **4. Create an SNS Topic**

### **Steps**

1. Open the AWS Management Console.
2. Search for Amazon SNS.
3. Navigate to Topics.
4. Click **Create topic**.
5. Select Standard as the topic type.
6. Enter the topic name `Enterprise-CloudWatch-Alerts`.
7. Review the configuration.
8. Click **Create topic**.

## **5. Create an Email Subscription**

### **Steps**

1. Open the `Enterprise-CloudWatch-Alerts` topic.
2. Navigate to the Subscriptions section.
3. Click **Create subscription**.
4. Select EMAIL as the protocol.
5. Enter the required email endpoint.
6. Create the subscription.
7. Open the confirmation email.
8. Click the confirmation link.
9. Verify that the subscription status changes to Confirmed.

The email endpoint is not displayed in this project documentation for privacy.

## **6. CloudWatch and SNS Integration**

The SNS topic `Enterprise-CloudWatch-Alerts` was selected in the CloudWatch alarm configuration.

The associated alarm is:

`Enterprise-App-Server-1-High-CPU`

### **CloudWatch Alarm Configuration**

| Property | Value |
|---|---|
| Alarm Name | `Enterprise-App-Server-1-High-CPU` |
| Metric | CPUUtilization |
| Threshold | Greater than 70% |
| Period | 5 minutes |
| Datapoints to Alarm | 1 out of 1 |
| SNS Topic | `Enterprise-CloudWatch-Alerts` |
| Alarm Actions | Enabled |

## **7. How SNS Notification Works**

The notification workflow is:

1. CloudWatch monitors the EC2 CPU utilization metric.
2. CPU utilization is evaluated against the configured 70% threshold.
3. If the threshold condition is met, the alarm enters the ALARM state.
4. CloudWatch triggers the configured SNS action.
5. SNS publishes the notification to the subscribed endpoint.
6. The confirmed email subscriber can receive the notification.

**Note:** The SNS subscription is confirmed and the CloudWatch alarm action is enabled. Actual alarm-triggered email delivery was not independently verified.

## **8. SNS Topic vs SNS Subscription**

| Component | Description |
|---|---|
| SNS Topic | Logical communication channel for messages |
| SNS Subscription | Defines where messages are delivered |
| Protocol | Defines the delivery method |
| Endpoint | Destination that receives the message |

In this project, the Standard SNS topic uses an EMAIL subscription.

## **9. Troubleshooting Scenarios**

### **Scenario 1: Email Subscription Pending Confirmation**

Possible causes:

- Confirmation email has not been opened.
- Confirmation link has not been clicked.
- Email was delivered to the spam folder.

**Solution:** Check the email inbox and complete the subscription confirmation.

### **Scenario 2: SNS Notification Not Received**

Possible causes:

- CloudWatch alarm action is disabled.
- Incorrect SNS topic is selected.
- Subscription is not confirmed.
- The alarm has not entered the configured notification state.

**Solution:** Verify the CloudWatch alarm action, SNS topic, and subscription status.

### **Scenario 3: SNS Subscription Is Deleted**

Possible causes:

- Subscription was accidentally deleted.
- Endpoint configuration was changed.

**Solution:** Create a new subscription and complete the confirmation process.

## **10. Security Best Practices**

- Keep SNS topic access restricted.
- Avoid exposing email addresses in public documentation.
- Review topic access policies.
- Use only authorized subscribers.
- Monitor notification configuration.
- Avoid publishing sensitive information in notifications.
- Review subscriptions regularly.

## **11. Limitations and Future Improvements**

Possible improvements include:

- Adding additional authorized subscribers where required.
- Testing actual CloudWatch alarm notification delivery.
- Reviewing SNS topic access policies.
- Configuring notification delivery monitoring.
- Integrating SNS with other monitoring and incident management services.

## **12. Conclusion**

Amazon SNS provides a notification mechanism for the Enterprise Multi-Tier Application.

In this project, a Standard SNS topic named `Enterprise-CloudWatch-Alerts` was created in the Mumbai region.

One EMAIL subscription was configured and its status was confirmed. The topic was also selected as the notification destination for the CloudWatch CPU alarm.

This implementation demonstrates AWS notification management, email subscriptions, and CloudWatch alarm integration.
