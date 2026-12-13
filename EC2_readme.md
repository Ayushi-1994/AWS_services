# AWS EC2

## Definition

Amazon EC2 (Elastic Compute Cloud) provides virtual servers in AWS.

EC2 allows us to run applications on cloud servers.

Examples:

- Django
- Flask
- FastAPI
- Java Applications
- Node.js Applications

--------------------------------------------------

## Why Do We Need EC2?

Applications need servers.

Instead of purchasing physical servers,
AWS provides virtual machines.

EC2 instances can be created in minutes.

--------------------------------------------------

## Real Life Analogy

Think of EC2 as renting a computer in the cloud.

Instead of buying a server,
you rent it from AWS.

--------------------------------------------------

## Main Components

Instance

Virtual machine running in AWS.

--------------------------------------------------

AMI

Amazon Machine Image.

Template used to create EC2 instances.

--------------------------------------------------

Security Group

Firewall rules for an EC2 instance.

--------------------------------------------------

EBS

Storage attached to EC2.

--------------------------------------------------

## Setup Steps

1. Open EC2 Console
2. Launch Instance
3. Select AMI
4. Select Instance Type
5. Configure Security Group
6. Attach Storage
7. Launch Instance

--------------------------------------------------

## Common Instance Types

t2.micro

Small workloads.
Common learning instance.

--------------------------------------------------

t3.medium

Medium workloads.

--------------------------------------------------

m5.large

General purpose applications.

--------------------------------------------------

c5.large

CPU intensive workloads.

--------------------------------------------------

r5.large

Memory intensive workloads.

--------------------------------------------------

## Advantages

- Full control of server
- Custom software installation
- Suitable for long-running applications
- Flexible configuration

--------------------------------------------------

## Limitations

- Server management required
- OS updates required
- Scaling must be configured

--------------------------------------------------

## Interview Questions

Q. When would you use EC2 instead of Lambda?

Answer:

Use EC2 when:

- Application runs continuously
- Long processing required
- Custom server configuration needed

--------------------------------------------------

Q. How would you deploy Django on AWS?

Answer:

Route53
   |
Load Balancer
   |
EC2
   |
Gunicorn
   |
Django
   |
RDS

--------------------------------------------------

Q. Which EC2 instance type would you choose?

Answer:

Depends on workload.

Small application:
t2.micro

General application:
m5.large

CPU intensive:
c5.large

Memory intensive:
r5.large

--------------------------------------------------

Q. What happens if EC2 fails?

Answer:

Application becomes unavailable.

Use:

Load Balancer
Auto Scaling

for high availability.

--------------------------------------------------

## Common Integrations

Load Balancer
RDS
S3
CloudWatch

--------------------------------------------------

## Real World Example

Django Application Hosting

Users
   |
   v
Load Balancer
   |
   v
EC2
   |
   v
Django
   |
   v
RDS

--------------------------------------------------

## Summary

EC2 provides virtual servers for hosting applications in AWS.
