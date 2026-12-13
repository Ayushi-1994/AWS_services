# AWS CloudWatch

## Definition

AWS CloudWatch is a monitoring and observability service.

It helps track:

- Server health
- Application performance
- Logs
- Metrics
- Alerts

--------------------------------------------------

## Why Do We Need CloudWatch?

Applications can fail.

Servers can run out of CPU or memory.

Errors can occur in Lambda functions.

CloudWatch helps detect problems quickly.

--------------------------------------------------

## Real Life Analogy

Think of CloudWatch as a CCTV and monitoring room.

It continuously watches:

- Servers
- Databases
- Applications

and alerts the team when something goes wrong.

--------------------------------------------------

## Main Features

Metrics

Logs

Dashboards

Alarms

Events

--------------------------------------------------

## Important Metrics

CPU Utilization

Memory Usage

Disk Usage

Network Usage

Request Count

Error Rate

--------------------------------------------------

## Setup Steps

1. Open CloudWatch Console
2. Select Resource
3. Enable Monitoring
4. View Metrics
5. Create Alarms
6. Configure Notifications

--------------------------------------------------

## How It Works

EC2
 |
 v
CloudWatch

Lambda
 |
 v
CloudWatch

RDS
 |
 v
CloudWatch

CloudWatch collects and displays metrics.

--------------------------------------------------

## Advantages

- Centralized monitoring
- Real time alerts
- Easy troubleshooting
- AWS integration

--------------------------------------------------

## Interview Questions

Q. Why do we need CloudWatch?

Answer:

To monitor application health and receive alerts.

--------------------------------------------------

Q. Can CloudWatch monitor Lambda?

Answer:

Yes.

CloudWatch records:

- Invocations
- Errors
- Duration

--------------------------------------------------

Q. Can CloudWatch monitor EC2?

Answer:

Yes.

Metrics include:

- CPU
- Network
- Disk

--------------------------------------------------

Q. How would you know your server is overloaded?

Answer:

CloudWatch metrics show high CPU utilization.

--------------------------------------------------

Q. How can CloudWatch send alerts?

Answer:

CloudWatch Alarm
      |
      v
SNS
      |
      v
Email/SMS

--------------------------------------------------

## Common Integrations

EC2
Lambda
RDS
SNS
Auto Scaling

--------------------------------------------------

## Real World Example

CPU Usage > 80%

CloudWatch Alarm
         |
         v
SNS
         |
         v
Email Alert

DevOps team gets notified.

--------------------------------------------------

## Summary

CloudWatch monitors AWS resources, collects metrics and sends alerts when issues occur.
