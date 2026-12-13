# AWS Auto Scaling

## Definition

AWS Auto Scaling automatically adds or removes servers based on traffic and workload.

--------------------------------------------------

## Why Do We Need Auto Scaling?

Traffic is not always constant.

Example:

Morning:
100 users

Evening:
10,000 users

One server may not handle peak traffic.

Auto Scaling automatically adjusts resources.

--------------------------------------------------

## Real Life Analogy

Think of a supermarket.

Few customers:

2 cashiers

Many customers:

10 cashiers

Auto Scaling works similarly.

--------------------------------------------------

## How It Works

Traffic Increases
        |
        v
Auto Scaling
        |
        v
Launch More EC2 Instances

Traffic Decreases
        |
        v
Auto Scaling
        |
        v
Terminate Extra Instances

--------------------------------------------------

## Main Components

Launch Template

Defines how new EC2 instances are created.

--------------------------------------------------

Auto Scaling Group

Group of EC2 instances.

--------------------------------------------------

Scaling Policy

Rules for adding or removing instances.

--------------------------------------------------

## Setup Steps

1. Create EC2 Instance
2. Create Launch Template
3. Create Auto Scaling Group
4. Configure Minimum Instances
5. Configure Maximum Instances 
6. Define Scaling Rules

--------------------------------------------------

## Advantages

- Automatic scaling
- Better availability
- Cost optimization
- Reduced manual effort

--------------------------------------------------

## Interview Questions

Q. Why use Auto Scaling?

Answer:

To handle changing traffic automatically.

--------------------------------------------------

Q. How does Auto Scaling know when to add servers?

Answer:

CloudWatch metrics.

Example:

CPU > 70%

Launch a new EC2 instance.

--------------------------------------------------

Q. Does Auto Scaling require Load Balancer?

Answer:

Usually yes.

Load Balancer distributes traffic across new servers.

--------------------------------------------------

Q. What is an Auto Scaling Group?

Answer:

A collection of managed EC2 instances.

--------------------------------------------------

## Common Integrations

CloudWatch

Load Balancer

EC2

--------------------------------------------------

## Real World Example

Traffic Spike

Users
   |
   v
Load Balancer
   |
------------------
|                |
EC2             EC2

Traffic increases

Auto Scaling launches:

-----------------------------
|      |      |      |      |
EC2   EC2    EC2    EC2    EC2

--------------------------------------------------

## Summary

Auto Scaling automatically adjusts the number of EC2 instances based on workload.
