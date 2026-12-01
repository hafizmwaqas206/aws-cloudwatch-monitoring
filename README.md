
# AWS CloudWatch Monitoring & Alerting

## Project Overview

A hands-on AWS monitoring project using Amazon CloudWatch and Amazon SNS to monitor an existing EC2-hosted e-commerce application.

This project demonstrates real-world infrastructure monitoring, CPU threshold alarms, automated email notifications, and performance dashboards.

## Architecture

```mermaid
flowchart TD
    A[Amazon EC2 - E-Commerce Server]
    B[Amazon CloudWatch Metrics]
    C[CPU Utilization Alarm]
    D[Amazon SNS Topic]
    E[Email Notification]
    F[CloudWatch Dashboard]

    A -->|CPU and Network Metrics| B
    B --> C
    C -->|CPU Average Above 70 Percent| D
    D --> E
    B --> F
    C -->|Alarm Status| F
```

## AWS Services Used

- Amazon EC2
- Amazon CloudWatch Metrics
- Amazon CloudWatch Alarms
- Amazon CloudWatch Dashboards
- Amazon SNS

## Monitoring Configuration

| Setting | Configuration |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| Monitored Resource | Existing Ubuntu EC2 Instance |
| CPU Metric | CPUUtilization |
| Statistic | Average |
| Evaluation Period | 5 minutes |
| Alarm Threshold | Greater than 70% |
| Datapoints to Alarm | 1 out of 1 |
| Missing Data | Treat as missing |
| Notification | Amazon SNS Email |

## CloudWatch Dashboard

Dashboard Name: `aws-ecommerce-monitoring-dashboard`

The monitoring dashboard includes:

1. EC2 CPU Utilization
2. Network In and Network Out
3. CPU Alarm Status

## CPU Alarm Practical Test

A controlled CPU load test was performed on the existing EC2 instance.

### Test Results

- CPU utilization increased above the configured 70% threshold.
- CloudWatch detected the threshold breach.
- The CPU alarm entered the ALARM state.
- Amazon SNS successfully delivered an email notification.
- Following the test, the alarm returned to the OK state.

### Verified Outcome

**CPU Monitoring → Threshold Breach → CloudWatch Alarm → SNS Email Alert**

## Dashboard Screenshot

![CloudWatch Monitoring Dashboard](screenshots/cloudwatch-dashboard.png)

## Skills Demonstrated

- AWS infrastructure monitoring
- EC2 CPU and network metrics
- CloudWatch alarm configuration
- SNS email notification integration
- Controlled alarm testing
- Monitoring dashboard creation
- Cloud troubleshooting

## Cost Considerations

CloudWatch alarms, dashboards, logs, and SNS notifications may incur AWS charges. Resources should be reviewed after testing.

## Project Scope

This project demonstrates EC2 metrics, CloudWatch alarms, SNS notifications, and dashboard monitoring.

Application log ingestion and CloudWatch Logs Insights are not yet implemented.

## Author

**Waqas Ishaq**

AWS Cloud & Linux Hands-On Portfolio
